# Purpose
Classes and functions that assist with memory allocation, memory management, lifetime management, and factory utilities.

# Allocation
This system is heavily influenced by Andrei Alexandrescu's 'CppCon 2015' lecture entitled '"std::allocator Is to Allocation what std::vector Is to Vexation"'.  It can be seen on YouTube here: [https://www.youtube.com/watch?v=LIb3L4vKZ7U](https://www.youtube.com/watch?v=LIb3L4vKZ7U)

## Allocators
Due in part to their composability, several categories of allocators exist.  Some allocators simply allocate and manage raw memory (**Simple Allocators**); some delegate requests to other allocators based on some criteria (**Behavioral Allocators**); and some are like a combination of the other two (**Complex Allocators**).

### MemoryBlock
Rather than passing around `void` pointers, allocators within the system accept
and return `MemoryBlock` objects.  These structs contain the following member variables:
> * `Ptr` - a pointer to an allocated block of a memory
> * `Size` - the size of the allocated block

Additionally, `MemoryBlock` objects are "less" and "equal" comparable and are convertible 
to `bool` for validity testing.

### Simple Allocators
  1. `NullAllocator` - Accepts and ignores allocation requests.
  2. `Mallocator` - Allocates memory using `std::malloc`.
  3. `AlignedMallocator` - Allocates aligned memory using platform-specific implementations (currently only **Win32**).
  4. `NedAllocator` - Allocates memory using `nedmalloc`.
  5. `AlignedNedAllocator` - Allocates aligned memory using nedmalloc.
  6. `StackAllocator` - Allocates memory using preallocated stack space.
  7. `AlignedStackAllocator` - Allocates aligned memory using preallocated stack space.

### Behavioral Allocators
  1. `AlignmentAllocator<A, U>` - Passes aligned allocation requests to **A** and unaligned to **B**.
  2. `FallbackAllocator<P, F>` - Requests are sent to **P**; **F** is tried upon failure.
  3. `SegregatorAllocator<T, S, L>` - Requests are sent to **S** if their size is less than T; and **L** otherwise.

### Complex Allocators
  1. `FreelistAllocator` - *In development*
  2. `AffixAllocator` - *In development*
  3. `BitmappedBlockAllocator` - *In development*
  4. `CascadingAllocator` - *In development*
  5. `Bucketizer` - *In development*

## STL Containers/Allocators

*In development*

# Factories/Lifetime Management

*In development*