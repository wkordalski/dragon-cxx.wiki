Support from compiler
---------------------

Pointers are marked in shadow stacks/heaps.

Do we want to support weak pointers? Then we should also mark it.

There's no difference between managed and unmanaged object pointer,
but there will be difference between weak and strong pointers. (if such will exist)

Support from library
--------------------

`Core.GC.XYZ` library should provide allocation function for allocating managed objects
and functions for management of garbage collection projects (enabling/disabling/on-demand running).

Then we can provide many different Garbage Collectors chosen during program linking.
