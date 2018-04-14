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
std::make_ptr<Widget>()只有一次内存分配，同时将Widget和control block创建出来。

