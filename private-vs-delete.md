如果不希望客户代码调用拷贝构造或者拷贝赋值函数，我们可以把它们声明为private，然后不定义方法体。但是成员函数和Friend函数仍然可以访问它们，编译时不会报错，直到Link的时候才会报错说找不到方法体。如果声明为=delete 同时为public, 在这种情况下，编译时就会报错。

delelte 还可以用在非成员函数上，例如我们有如下的函数:
bool isLucky(int num);
下面这些调用其实都是可以运行的，因为C++的隐式转换（其实是C遗留下的特性）
isLucky('a')
isLucky(true)
isLucky(3.2)
我们可以用delete来声明那些不希望的overload
isLucky(char)=delete
isLucky(bool)=delete
isLucky(double)=delete


