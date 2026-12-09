# 网易 C++ 二面：成员函数 delete this 有什么问题

来源：[网易C++二面：成员函数中 delete this有什么问题？](https://www.bilibili.com/video/BV1nPkCzmECM?vd_source=c879317db216a66b04538be69b7cc5b5)

## 问题

成员函数 delete this 有什么问题？

## 解答 

在成员函数中 delete this 语法合法，但极其危险。主要由两大问题：

1. delete 后继续访问对象，造成未定义行为
2. 对非堆对象 delete，造成程序崩溃

如果一定要用：

1. 对象必须是 new 出来（技巧：把析构函数设置为 private）
2. delete 后立即 return（必须：后面不能有任何代码）
3. 确保外部不再使用该对象



## 问题一：delete 后继续访问对象

delete this 做了两件事情：

1. 调用了析构函数
2. 释放了 this 指向的内存

执行完后，内存已归还系统，但成员函数还没执行完，this 指针变成了悬挂指针。

三种典型错误：

* 访问成员变量：内存已经释放，读到垃圾数据或崩溃
* 调用成员函数：函数内部访问成员，同样是未定义行为
* 外部继续使用指针：调用者不知道对象已销毁，产生悬挂指针

具体案例：

```cpp
#include <iostream>

class Player {
    int hp = 100;
    int mp = 50;
    
    void attack() {
        std::cout << "hp: " << hp << std::endl;
    }
    
    void die() {
        delete this;
        // 错误1：访问成员变量
        std::cout << "hp: " << hp << std::endl;
        // 错误2：访问成员函数
        attack();
    }
};

int main() {
    Player* player = new Player();
    player->die();
    // 错误3：外部继续使用已删除对象，悬挂指针
    player->attack();
    return 0;
}
```



## 问题二：对非堆对象 delete 会崩溃

delete 只能用于 new 分配的堆内存，如果对栈对象、全局对象、静态对象执行 delete：

* 试图释放不属于堆的内存
* 导致堆损坏（heap corruption）
* 程序直接崩溃

```cpp
#include <iostream>

class Resource {
 public:
    int id;
    Resource(int i) : id(i) {}
    ~Resource() {}
    void release() {
        delete this;
    }
};

Resource globalRes(1);

int main() {
    Resource staskRes(2);
    static Resource staticRes(3);
    // 崩溃
    // globalRes.release();
    // stackRes.release();
    // staticRes.release();
    return 0;
}
```

