C++11 中 memory deallocation, e.g. operator delete, operator delete[], 以及析构函数destructor, 不管用户自定义的还是编译器生成的， 都是隐式声明为noexcept的， 所以这些函数中是不应该抛出异常的。

唯一例外的情况是成员变量类型，不管继承下来的还是成员变量内部变量, 显示声明其析构函数为noexcept(false)，那么包含这样成员变量的类的destructor就不会隐式声明为noexcept, 但是这样的析构函数很少见，在C++标准库里是没有的。
如果一个对象被标准库使用，例如存放到container里了，或者传到algorithm 里面，其析构函数抛出了异常，那程序的行为将是undefined的。