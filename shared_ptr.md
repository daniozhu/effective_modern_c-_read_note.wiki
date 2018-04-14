shard_ptr的大小是裸指针的两倍， 因为其内部包含了两个裸指针， 一个指向资源，另一个指向该资源的计数器（reference count)

下面的代码模拟了这个实现：
https://github.com/daniozhu/effective_modern_c-_read_note/blob/master/DZxSharedPtr

STL的实现应该如下图所示：
![](https://github.com/daniozhu/effective_modern_c-_read_note/blob/master/emcp_04in02.png)


创建std::shared_ptr的时候推荐用std::make_shared

例如下面的函数
processWidget(std::shard_ptr<Widget> widget, int priority)

我们这样调用processWidget(std::shared_ptr<Widget>(new Widget), caculatePriority())

编译器生成的调用可能如下：
1. new Widget
2. call caculatePriority()
3. construct std::shared_ptr with the raw pointer from new Widget

如果在调caculatePriority()的时候出现异常， new Widget分配的内存就leak了。

换成std::make_shared可以解决这个问题
processWidget(std::make_shared<Widget>(), caculatePriority())

make_shared还有个好处是可以减少内存分配的次数 ，std::shared_ptr<Widget>(new Widget) 会产生两次动态内存分配，先后创建Widget（new Widget）和control block. 
std::make_shared<Widget>()一次将Widget和control block所需要的内存分配出来。

std::make_shared 也有局限性，例如它不能指定自定义的deleter, std::shared_ptr<Widget> spw(new Widget, widgetDeleter)

std::make_unique有类似的情况， 但是它在C++14才可用， std::make_shared在C++11就有了。

std::make_shared还存在std::make_unique没有的问题。
一个是如果类重写了operator new 和 operator delete, 那么这个类就不适合用std::make_shared， 因为make_shared会用std::allocate_shared分配能够容纳类object和control block的内存块， 这和用户重写的new 是不兼容的。
std::make_shared分配同一个内存块给control block和类对象，当对象的reference count为零时，它的析构函数被调用，但是这个内存块也还不能够被释放，因为control block还存有其他一些信息， 比如weak_ptr 的reference count. 它可能还不为零。只有control block也被析构后，整个内存块才可以被释放。