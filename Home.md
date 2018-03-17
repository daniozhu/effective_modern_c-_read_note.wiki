int main()
{
    std::unordered_map<std::string, Box> boxes;
    boxes.emplace("b1", Box());
    boxes.emplace("b2",Box());

    // std::unorderedmap 的key是不允许修改的， 所以其中pair的类型应该是
    //for (const std::pair<std::string, Box>& b : boxes)
    for(const auto& b : boxes)
    {
        //std::cout << b.second << std::endl;
        auto key = b.first;
    }
}