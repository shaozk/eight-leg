# 阿里 C++ 一面：lambda 相关面试题

来源：[阿里C++一面：lambda表达式相关面试题【码农Mark】](https://www.bilibili.com/video/BV16cykzmEnh?vd_source=c879317db216a66b04538be69b7cc5b5)

## 问题描述

1. 一个类的成员函数中有一个 lambda 表达式，可以访问这个类的私有成员吗？如何访问，如何传参？
1. lambda 表达式可以拷贝吗？
1. lambda 表达式按值捕获变量 a，再拷贝这个 lambda 表达式是什么结果？

## 解答

### 1. lambda 表达式在累成员函数中可以访问这个类的私有成员吗？

可以，有两种方式：

* 通过捕获 this 指针来访问私有成员
* 通过 std::bind 将 this 指针传递到 lambda 表达式参数中

```cpp
class AnyClass {
private:
	int private_data = 42;
public:
    void func() {
        // 通过 this 捕获
        auto lambda = [this]() {
            return private_data;
        };
        std::cout << lambda() << std::endl;
    }
};
```



### 2. Lambda 表达式可以拷贝吗？

可以，但是有限制条件：取决于捕获的对象是否可以拷贝。

可以拷贝的情况：

* 值捕获
* 引用捕获

不可以拷贝的情况：

* unique_ptr 
* mutex
* 类是不可以拷贝对象（禁用拷贝构造）

### 3. lambda 表达式按值捕获变量 a，再拷贝这个 lambda 表达式是什么结果？

有两个独立的 lambda 对象，各自拥有变量 a 的副本：

* 拷贝后的 lambda 有自己独立的捕获变量副本
* 修改一个 lambda 的捕获变量不会影响另一个
* lambda 内部修改的是副本，不影响外部原始变量
* 如果 lambda 是 mutable 的， 每个拷贝维护自己的状态变化

注意：如果是拷贝引用的话，就会共同变化了。

