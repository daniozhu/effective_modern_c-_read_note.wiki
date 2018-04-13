some typical usages for std::weak_ptr which doesn't increase the ref count of the object it points to. 
notes: std::weak_ptr can only work with std::shared_ptr, but not std::unique_ptr

user case1: cache
https://github.com/daniozhu/effective_modern_c-_read_note/blob/master/weakptr_cache

user case1: observer pattern
https://github.com/daniozhu/effective_modern_c-_read_note/blob/master/weakptr_observer

anytime when there could be a dangle pointer, we can consider using std::weak_ptr, meaning we just want to access the object but don't want to control its lifetime.
