std::unorderedmap 的key是不允许修改的，原因猜测是因为内部按key的hash值存放在不同的bucket中以实现快速访问，但是unordered_map是不支持按key重新排序的，所以如果允许修改key的值的话，hash值变了，必须更改它存放的bucket，即重新排序.
所以如下其pair的类型应该是std::pair<const std::string，Box>，如果b声明为std::<std::string, Box>&, 每次loop会生成临时的一个符合声明的pair, 然后b引用它，进而导致临时构造Box.
``
 std::unordered_map<std::string, Box> boxes;
    for (const std::pair<std::string, Box>& b : boxes)
    {
        auto key = b.first;
    }

``
   如果我们用auto则可以避免这种情况,编译器会自动为我们生成符合要求的声明。
 for(const auto& b : boxes)
    {
        //std::cout << b.second << std::endl;
        auto key = b.first;
    }
