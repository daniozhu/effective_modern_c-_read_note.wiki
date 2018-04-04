C++11 增加了2个编译器可能自动生成的特殊成员函数，它们是move constructor 和move assignment. 之前的4个是default constructor, destructor, copy constructor, copy assignment.

move operations 只有在需要的时候才会被编译器生成， 对类包括父类的非静态的成员变量执行memberwise 的 move， 对于不支持move的成员变量，则用copy operation的方式进行。

和其他copy operations类似， 如果我们显示申明了那些move operations,则编译器不会再帮我们自动生成。
但是copy constructor 和copy assignment 是相互独立的，我们自己申明其中一个不会阻止编译器生成另外一个， 然后对于move constructor 和move assignment, 只要我们显示申明其中一个，编译器便不会再为我们生成另外一个，其中的原因可能是编译器认为我们显示申明了其中一个move operation, 那就意味着默认的memberwise 的move是不符合要求的，

在编译器是否生成这些特殊成员函数上有些条件约束:

