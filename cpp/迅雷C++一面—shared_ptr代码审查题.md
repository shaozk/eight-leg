# 迅雷 C++ 一面：shared_ptr 代码审查题

来源：[迅雷C++一面：shared_ptr 代码审查题【码农Mark】](https://www.bilibili.com/video/BV1EU1jzCEG9?vd_source=c879317db216a66b04538be69b7cc5b5)

## 题目描述
```cpp
class DownloadTask {
public:
  void start() {
    loop.post([this] {
      onData();
    })
  }
  void onData();
};

auto* task = new DownloadTask;
task->start();

delete task;
```

1. 读一下这段代码，看看什么问题？
2. 介绍一下 shared_ptr
3. 怎么解决循环引用
4. 为什么增加一个 weak_ptr 就可以解决循环引用问题
5. 使用 weak_ptr 时，怎样保证它所引用的对象不会在使用过程中被释放？
6. 共享指针线程安全吗？
7. 既然共享指针本身并非完全线程完全，为什么还要把它的引用计数设计成线程安全？
8. 多个 shared_ptr 最终是共享同一个控制块吗？

## 解答

### 1. 读一下这段代码，看看什么问题？

没有任何机制确保回调执行时对象还活着，真正执行 lambda 时，this 可能悬空，属于 use-after-free 未定义行为。

main thread ---> new DownloadTask ---> task->start() ---> delete task --->
                                                         (释放对象指针)

loop thread -------------------------------------------------------------> this->onData() --->
                                                                          (访问已释放对象指针)

loop.post() 中的 lambda 表达式不知道在何时执行，如果在 delete task 之后执行的话，this 指针指向一个悬空指针。
此时调用 onData() 会造成未定义行为（use after free）。如果 onData() 访问 DownloadTask 的成员变量，程序直接崩溃，
没有访问就不会崩溃。

注意：未定义行为不一定马上崩溃，onData() 没有访问数据成员，看起来就会正常；new/delete 中间有异常或提前返回，会造成内存泄漏。

解决方法：

方法一：对象销毁后，不再执行回调
```cpp
class DownloadTask : public std::enable_shared_from_this<DownloadTask> {
public:
  void start() {
    loop.post([weak = weak_from_this()] {  // C++ 17
      if (auto self = weak.lock()) {
        self->onData();
      }
    });
  }
  void onData();
};

auto task = std::make_shared<DownloadTask>();
task->start();
task.reset();
```

方法二：对象必须活到回调执行完成后
```cpp
  void start() {
    loop.post([self = shared_from_this()] {
      self->onData();
    }); 
  }
```


### 2. 介绍一下 shared_ptr

* shared_ptr 是一个共享所有权的智能指针，智能说的是它能自动释放资源
* 多个 shared_ptr 可以共享同一份资源，共享通过引用计数实现，是 RAII 的应用
  * 拷贝构造/赋值，强引用计数+1
  * 移动构造/赋值，引用计数不变，所有权转移
* 最后一个拥有者自动释放资源
  * 析构/reset()，q强引用计数-1
  * 强引用计数减到0，调用删除器销毁对象
* shared_ptr 内存模型，由元素指针和控制块指针两部份组成
  * 元素/数据指针指向被管理对象
  * 控制块指针指向控制块（堆上）
    * 强引用计数（原子）
    * 弱引用计数（原子）
    * 删除器
    * 指向被管理对象的指针
  * 注：强计数归零 -> 销毁对象；强、弱引用全部消失 -> 释放控制块
  

### 3. 怎么解决循环引用

首先知道什么是循环引用，指的是 shared_ptr 对象之间互相持有对方的 shared_ptr 对象，导致强引用计数永远不为 0。
* 也有可能是更长的环
* 或对象持有捕获自身 shared_ptr 的回调

```cpp
struct B;
struct A {
  std::shared_ptr<B> b;
};
struct B {
  std::shared_ptr<A> a;
};
{
  auto pa = std::make_shared<A>();
  auto pb = std::make_shared<B>();
  pa->b = pb;
  pb->a = pa;
}
```

解决循环引用，只需要将其中一个持有 shared_ptr 对象改为 weak_ptr。


### 4. 为什么增加一个 weak_ptr 就可以解决循环引用问题

* weak_ptr 指向对象但是不拥有对象
* 只增加弱引用计数，不增加强引用计数
* 对象销毁由强引用计数决定


### 5. 使用 weak_ptr 时，怎样保证它所引用的对象不会在使用过程中被释放？

调用 lock()，把 weak_ptr 提升为 shared_ptr。
注：lock() 是原子性操作

```cpp
if (std::shared_ptr<Foo> sp = weak.lock()) {
  sp->work();
  sp->finish();
}
```


### 6. 共享指针线程安全吗？

* 引用计数线程安全，共享资源线程不安全
  * 控制块的引用计数：原子操作（安全）
  * 同一个 shared_ptr 变量并发读写：数据竞争（不安全）
  * 指向的对象 T：不提供任何保护（不安全）
  

进一步：为什么同一个 shared_ptr 并发读写不安全？

* shared_ptr 内部有两个指针，赋值时要更新两个指针并调整新旧两个计数
* 整个过程不是一个原子操作
* C++ 20: std::atomic<std::shred_ptr<T>> 就是解决该问题


### 7. 既然共享指针本身并非完全线程完全，为什么还要把它的引用计数设计成线程安全？

* 因为 shared_ptr 应该和普通类型对齐
* 不同 shared_ptr 之间的拷贝、赋值、析构、传参、返回、捕获，像普通变量一样用
* 同一个 shared_ptr 变量的并发写，像普通变量一样要加锁；指向资源的内容，像普通对象自己管


### 8. 多个 shared_ptr 最终是共享同一个控制块吗？

只有从已有的 shared_ptr/weak_ptr 派生出来的才能共享控制块。
* 由拷贝得到：同一控制块
* 统一裸指针构造两次：不同控制块

enable_shared_from_this() 原理:
* 基类藏了一个 weak_ptr
* 第一个 shared_ptr 接管对象时将其初始化
* 之后 shared_from_this() 从它提升，因此复用同一个控制块
