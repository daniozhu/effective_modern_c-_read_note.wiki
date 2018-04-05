C++11 增加了2个编译器可能自动生成的特殊成员函数，它们是move constructor 和move assignment. 之前的4个是default constructor, destructor, copy constructor, copy assignment.

move operations 只有在需要的时候才会被编译器生成， 对类包括父类的非静态的成员变量执行memberwise 的 move， 对于不支持move的成员变量，则用copy operation的方式进行。

和其他copy operations类似， 如果我们显示申明了那些move operations,则编译器不会再帮我们自动生成。
但是copy constructor 和copy assignment 是相互独立的，我们自己申明其中一个不会阻止编译器生成另外一个， 然后对于move constructor 和move assignment, 只要我们显示申明其中一个，编译器便不会再为我们生成另外一个，其中的原因可能是编译器认为我们显示申明了其中一个move operation, 那就意味着默认的memberwise 的move是不符合我们要求的，那么另外一个move operation 中的默认memberwise 的move 也是不符合我们要求的，所以不能用自动生成的。

更进一步，如果我们显示声明了任何copy operation， 则编译器不会再为我们生成默认的move operations, 其中的原因也许是编译器认为既然默认的memberwise copy不符合我们要求，那么memberwise move也很有可能不符合我们的要求，所以它不再自动生成。
同样的，如果我们显示声明了任何move operation, 则编译器不再生成默认的copy operations。

**三定律** ： Rule of Three
如果显示声明了copy constructor, copy assignment operator, destructor中的任意一个或两个，其他的很有可能也需要显式申明出来。
显示声明它们中的任意一个，意味着默认的实现无法正确处理resource manangement, 那么很有可能需要在所有三个地方都自己处理, 比如destructor中正确的释放资源。所以如果显示声明了destructor, 那就意味着有资源需要自己handle, 默认的memberwise 的copy operations无法满足需要，暗示我们需要自己提供copy operations.
注意， c++11里显示申明destructor并不会阻止编译器生成默认的copy operations, 但它是一个信号，提示我们需要提供资金的copy operations.

所以如果需要的话，编译器只有在以下情况都为True的情况下才会生成默认的move operations：
* 没有显式声明任何copy operations
* 没有显式声明任何move operations
* 没有显式声明destructor
