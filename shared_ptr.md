shard_ptr的大小是裸指针的两倍， 因为其内部包含了两个裸指针， 一个指向资源，另一个指向该资源的计数器（reference count)

下面的代码模拟了这个实现：
https://github.com/daniozhu/effective_modern_c-_read_note/blob/master/DZxSharedPtr

STL的实现应该如下图所示：
![](https://github.com/daniozhu/effective_modern_c-_read_note/blob/master/emcp_04in02.png)
