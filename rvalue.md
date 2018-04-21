首先要明确一点，所有的参数的都是左值（lvalue）,即使它的类型是右值引用，如下, w是lvalue, 类型为rvalue reference.
`
void f(Widget&& w)
`
