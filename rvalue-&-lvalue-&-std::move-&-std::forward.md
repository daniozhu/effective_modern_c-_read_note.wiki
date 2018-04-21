首先要明确一点，所有的参数的都是左值（lvalue）,即使它的类型是右值引用，如下, w是lvalue, 类型为rvalue reference.

`
void f(Widget&& w)
`

表达式的类型与它是lvalue还是rvalue没有关系，判断一个表达式是lvalue还是rvalue的依据主要是看能否取得它的地址，能就是lvalue,反之rvalue.
上面例子我们可以在f函数中去取w的地址，i.e. auto p = &w;
