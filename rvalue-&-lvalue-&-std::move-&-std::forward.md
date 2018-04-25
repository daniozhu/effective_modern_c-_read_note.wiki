首先要明确一点，所有的参数的都是左值（lvalue）,即使它的类型是右值引用，如下, w是lvalue, 类型为rvalue reference.

`
void f(Widget&& w)
`

表达式的类型与它是lvalue还是rvalue没有关系，判断一个表达式是lvalue还是rvalue的依据主要是看能否取得它的地址，能就是lvalue,反之rvalue.
上面例子我们可以在f函数中去取w的地址，i.e. auto p = &w;

* std::move 无条件的执行cast to rvalue, 它本身不会move任何东西
* std::forward 只有在参数本身绑定的是一个rvalue的时候才会cast to rvalue
* 在运行时， 两者不会干任何事情
* 对const 对象调用std::move会被当成copy, e.g. const std::string val = "test"; auto val2 = std::move(val); //val被拷贝到val2, 而不是move, 即val2调用std::string的copy构造函数而不是move构造函数, 因为val被申明为const,它无法被move.


下面的param叫做universal reference, 它既可以代表rvalue reference, 也可以代表lvalue reference, 甚至包含const, violatle.
`
template<typename T>
void f(T&& param);    // param is universal reference.

Widget w;
f(w);   // lvalue passed to f, param's type is Widget&, i.e. an lvalue reference.

f(std::move(w));  // rvalue passed to f, param's type if Widget&&, i.e. an rvalue reference.

`