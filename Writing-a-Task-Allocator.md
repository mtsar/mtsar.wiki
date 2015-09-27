Given a worker ![w](http://tex.s2cms.ru/svg/w), a task allocator has to provide an allocation ![Task Allocation](http://tex.s2cms.ru/svg/w%20%5Crightarrow%20t).

## Implementation Checklist

* [x] Open this page.
* [ ] Implement the `allocate(Worker worker, int n)` method that handles multiple tasks—the singleton case is handled by a default method of `TaskAllocator`.
* [ ] Make sure that your implementation deals with special answer types, e.g. `skip`.
* [ ] Ensure that your implementation is _stateless_, i.e. given the same input parameters, an existent allocator should produce the same output as a new one.