# Purpose
Classes and functions that assist with memory allocation, memory management, lifetime management, and factory utilities.

# Allocation
This system is heavily influenced by Andrei Alexandrescu's *CppCon 2015* lecture entitled *"std::allocator Is to Allocation what std::vector Is to Vexation"*.  It can be seen on YouTube here: [https://www.youtube.com/watch?v=LIb3L4vKZ7U](https://www.youtube.com/watch?v=LIb3L4vKZ7U)

### MemoryBlock
Rather than passing around `void` pointers, allocators within the system accept and return `MemoryBlock` objects.  These structs contain a pointer to an allocated memory block and the available size of the block.  Although many of the allocators that follow are able to deallocate by pointer alone, it should never be assumed that this is always the case.  The `Freelist`, for example, requires both the pointer and the size to correctly deallocate previously aligned allocations.

`MemoryBlock` objects are "less" and "equal" comparable to one another and are `bool`-convertible for validity testing.  For brevity, the system uses the `Blk` alias to refer to `MemoryBlock` objects.

### Support Overview
| Allocator             | Allocate | Reallocate | Deallocate | AllocateAll | DeallocateAll |
| --------------------- |:--------:|:----------:|:----------:|:-----------:|:-------------:|
| NullAllocator         | A/U      | A/U        | A/U        | A/U         | Y             |
| Mallocator            | U        | U          | U          | -           | N             |
| AlignedMallocator     | A/U      | A/U        | A/U        | -           | N             |
| NedAllocator          | U        | U          | U          | -           | N             |
| AlignedNedAllocator   | A/U      | A/U        | A/U        | -           | N             |
| StackAllocator        | U*       | -          | U          | U*          | Y             |
| AlignedStackAllocator | A/U      | -          | -          | A/U         | Y             |
| FreelistAllocator     | A/U      | -          | A/U        | -           | Y             |
| HeapAllocator         |          |            |            |             |               |
| StaticHeapAllocator   | U*       | -          | -          | U*          | Y             |
| BuddyHeapAllocator    |          |            |            |             |               |
| AffixAllocator        | U*       | U*         | U          | -           | N             |
| CascadingAllocator    | A/U      | A/U        | A/U        | -           | Y             |

   \* **A** = Support for (arbitrarily) aligned allocations  
   \* **U** = Support for unaligned allocations  
   \* __U*__ = Unaligned allocations have a uniform, configurable alignment
  
  
## Allocators
  
### NullAllocator
Accepts and ignores allocation requests.

---

### Mallocator
Allocates memory using `std::malloc`.

---

### AlignedMallocator
Allocates aligned memory using platform-specific implementations.  
*Only __Win32__ is currently supported.*

---

### NedAllocator
Allocates memory using [nedmalloc](http://www.nedprod.com/programs/portable/nedmalloc/).

---

### AlignedNedAllocator
Allocates aligned memory using [nedmalloc](http://www.nedprod.com/programs/portable/nedmalloc/).

---

### StackAllocator\<size_t, size_t\>
Allocates memory using preallocated stack space.  

Template Parameters:  
> `size_t Bytes` - The amount of stack memory this allocator will preallocate and manage (in bytes).  
> `size_t Alignment` - The alignment of all allocations.  Default: `alignof(std::max_align_t)`.

---

### AlignedStackAllocator\<size_t, size_t\>
Allocates aligned memory using preallocated stack space.

Template Parameters:  
> `size_t Bytes` - The amount of stack memory this allocator will preallocate and manage (in bytes).  
> `size_t Alignment` - The alignment of all allocations.  Default: `alignof(std::max_align_t)`.  

---

### AlignmentAllocator\<class, class\>
Passes aligned allocation requests to the allocator **AlignedAllocator** and unaligned requests to allocator **UnalignedAllocator**.

Template Parameters:  
> `class AlignedAllocator` - The allocator type to use for aligned allocations.  
> `class UnalignedAllocator` - The allocator type to use for unaligned allocations.  

---

### FallbackAllocator\<class, class\>
All allocation requests are sent to **PrimaryAllocator**.  If the primary allocator fails to handle the request, it is sent to the **FallbackAllocator**.

Template Parameters:  
> `class PrimaryAllocator` - The primary allocator type.  
> `class FallbackAllocator` - The fallback allocator type.  

---

### SegregatorAllocator\<size_t, class, class\>
Allocation requests that are *less than* **Threshold** bytes are sent to the **SmallAllocator**.  Requests that are *greater than or equal to* **Threshold** bytes are sent to the **LargeAllocator**.

Template Parameters:  
> `size_t ThresholdBytes` - The threshold (in bytes).  
> `class SmallAllocator` - The small allocator type.  
> `class LargeAllocator` - The large allocator type.  

---

### LinearSegregatorAllocator\<typename...\>
This is a TMP that expands into a chain of `SegregatorAllocator` types.  The allocators are arranged in a *linear formation*.  Because C++ does not allow type and non-type template parameters to be mixed into the same parameter pack, the `SegregatorAllocator` threshold parameters must be wrapped into `std::integral_constant<size_t>` objects.

The usage methods below assume the following:
```cpp
// Normally, these would be complex allocators
using AllocA = Epic::NullAllocator;
using AllocB = Epic::NullAllocator;
using AllocC = Epic::NullAllocator;
using AllocD = Epic::NullAllocator;
using AllocE = Epic::NullAllocator;
using AllocF = Epic::NullAllocator;

// Allocator1 is what a manually written chain would look like.
using Allocator1 = Epic::SegregatorAllocator<
			32, AllocA, Epic::SegregatorAllocator<
			64, AllocB, Epic::SegregatorAllocator<
			128, AllocC, Epic::SegregatorAllocator<
			256, AllocD, Epic::SegregatorAllocator<
			512, AllocE,
			AllocF>>>>>;
```

Usage Method #1:  
```cpp
// Alias for clarity
template<size_t T, class A> 
using Bucket = Epic::SegregatorBucket<T, A>;

// Allocator2 will expand into a type that is equivalent to Allocator1
using Allocator2 = Epic::LinearSegregatorAllocator<
			Bucket<32,  AllocA>,	// Allocations less than 32 bytes will use AllocA
			Bucket<64,  AllocB>,	// Allocations between [32..63] bytes will use AllocB
			Bucket<128, AllocC>,	// Allocations between [64..127] bytes will use AllocC
			Bucket<256, AllocD>,	// Allocations between [128..255] bytes will use AllocD
			Bucket<512, AllocE>,	// Allocations between [256..511] bytes will use AllocE
			AllocF>;				// Allocations greater than 511 bytes will use AllocF

// std::is_same<Allocator1, Allocator2>::value - Result: true
```

Usage Method #2:
```cpp
// Alias for clarity
template<size_t N> 
using Thr = std::integral_constant<size_t, N>;

// Allocator3 will expand into a type that is equivalent to Allocator1
using Allocator3 = Epic::LinearSegregatorAllocator<
			Thr<32>,  AllocA,	// Allocations less than 32 bytes will use AllocA
			Thr<64>,  AllocB,	// Allocations between [32..63] bytes will use AllocB
			Thr<128>, AllocC,	// Allocations between [64..127] bytes will use AllocC
			Thr<256>, AllocD,	// Allocations between [128..255] bytes will use AllocD
			Thr<512>, AllocE,	// Allocations between [256..511] bytes will use AllocE
			AllocF>;				// Allocations greater than 511 bytes will use AllocF

// std::is_same<Allocator1, Allocator3>::value - Result: true
```

---

### BinarySegregatorAllocator\<typename...\>
This is a TMP that expands into a chain of `SegregatorAllocator` types.  The allocators are arranged in a *binary tree formation*.  Because C++ does not allow type and non-type template parameters to be mixed into the same parameter pack, the `SegregatorAllocator` threshold parameters must be wrapped into `std::integral_constant<size_t>` objects.

The usage methods below assume the following:
```cpp
// Normally, these would be complex allocators
using AllocA = Epic::NullAllocator;
using AllocB = Epic::NullAllocator;
using AllocC = Epic::NullAllocator;
using AllocD = Epic::NullAllocator;
using AllocE = Epic::NullAllocator;
using AllocF = Epic::NullAllocator;

// Allocator1 is what a manually written chain would look like.
// Figuring out the correct ordering and nesting can get confusing.
using Allocator1 = Epic::SegregatorAllocator<
			128, 
			Epic::SegregatorAllocator<
				64, 
				Epic::SegregatorAllocator<32, AllocA, AllocB>, 
				AllocC>, 
			Epic::SegregatorAllocator<256, AllocD, AllocE>>;
```

Usage Method #1:  
```cpp
// Alias for clarity
template<size_t T, class A> 
using Bucket = Epic::SegregatorBucket<T, A>;

// Allocator2 will expand into a type that is equivalent to Allocator1
using Allocator2 = Epic::BinarySegregatorAllocator<
			Bucket<32,  AllocA>,	// Allocations less than 32 bytes will use AllocA
			Bucket<64,  AllocB>,	// Allocations between [32..63] bytes will use AllocB
			Bucket<128, AllocC>,	// Allocations between [64..127] bytes will use AllocC
			Bucket<256, AllocD>,	// Allocations between [128..255] bytes will use AllocD
			Bucket<512, AllocE>,	// Allocations between [256..511] bytes will use AllocE
			AllocF>;				// Allocations greater than 511 bytes will use AllocF

// std::is_same<Allocator1, Allocator2>::value - Result: true
```

Usage Method #2:
```cpp
// Alias for clarity
template<size_t N> 
using Thr = std::integral_constant<size_t, N>;

// Allocator3 will expand into a type that is equivalent to Allocator1
using Allocator3 = Epic::BinarySegregatorAllocator<
			Thr<32>,  AllocA,	// Allocations less than 32 bytes will use AllocA
			Thr<64>,  AllocB,	// Allocations between [32..63] bytes will use AllocB
			Thr<128>, AllocC,	// Allocations between [64..127] bytes will use AllocC
			Thr<256>, AllocD,	// Allocations between [128..255] bytes will use AllocD
			Thr<512>, AllocE,	// Allocations between [256..511] bytes will use AllocE
			AllocF>;				// Allocations greater than 511 bytes will use AllocF

// std::is_same<Allocator1, Allocator3>::value - Result: true
```

---
			
### FreelistAllocator\<class, size_t, size_t, size_t, size_t, size_t, size_t\>
Uses the backing **Allocator** to preallocate memory blocks in batches.  Each batch is broken into individual blocks the size of **MaxAllocationSize** and added to a freelist.  This freelist is embedded within the free blocks to eliminate memory overhead costs.  Although allocating from the freelist is generally very quick, two significant drawbacks are present: 1) memory is never actually reclaimed, only pushed back onto the freelist, and 2) The freelist is maintained through a linked list, which results in very poor cache coherency.

Template Parameters:  
> `class Allocator` - The backing allocator type.  
> `size_t BatchSize` - The number of free blocks that will be allocated with each batch.  
> `size_t BatchLimit` - The maximum number of batches this freelist will allocate from the backing allocator.  
> `size_t MaxAllocationSize` - The maximum size to allocate.  
> `size_t MinAllocationSize` - The minimum size to allocate.  Default: `0`.  
> `size_t PreallocateBatches` - The number of batches to preallocate.  Default: `1`.  
> `size_t DefaultAlignment` - The default alignment of allocations.  Default: `alignof(std::max_align_t)`.  

---

### AffixAllocator\<class, class, class\>
An allocator which constructs **Prefix** and/or **Suffix** objects around allocation requests.  Setting either type to `void` will disable that affix.  Although this allocator cannot perform arbitrarily aligned allocations, it *will* respect the default alignment of the underlying allocator.  Affixes are especially useful for corruption detection and storing per-allocation statistics.

Template Parameters:  
> `class Allocator` - The underlying allocator type.  
> `class Prefix` - The type of object to construct before each allocation.  
> `class Suffix` - The type of object to construct after each allocation.  Default: `void`.  

---

### CorruptionGuardedAllocator\<class, GuardMode, class, class, size_t\>
An alias for an `AffixAllocator`.  The **Prefix** and/or **Suffix** are set to `PatternGuard` objects, which write a special **Pattern** value around other allocated blocks.  When the blocks are freed, the current value is compared to this pattern.  If they don't match, the memory has been corrupted.  The **DebugResponsePolicy** and **ReleaseResponsePolicy** policies determine the course of action to take when corruption is detected in Debug or Release mode (respectively).
  
Template Parameters:  
> `class Allocator` - The underlying allocator type.  
> `GuardMode Mode` - An enumerable value determining where to place guards \[Values: `Before`, `After`, `Both`\].  Default: `After`.  
> `class DebugResponsePolicy` - Policy class determining the Debug mode corruption response.  Default: `GuardResponseAssert`.  
> `class ReleaseResponsePolicy` - Policy class determining the Release mode corruption response.  Default: `GuardResponseCErr`.  
> `size_t Pattern` - The pattern of bytes to write into the affixes.  Default: `0xDEADC0DE`.  

Available Response Policies:
> `GuardResponseIgnore` - No corruption test is performed.  
> `GuardResponseCOut` - When corruption is detected, output a message to the `std::cout` stream.  
> `GuardResponseCErr` - When corruption is detected, output a message to the `std::cerr` stream.   
> `GuardResponseAssert` - When corruption is detected, an assertion will fail.  
> `GuardResponseThrow` - When corruption is detected, a `MemoryCorruptedException` is thrown.  

---

### CascadingAllocator\<class, class\>
A lazily-grown chain of **TemplateAllocator**s.  When an allocation is requested, the chain is searched for an allocator that can handle it.  If no allocator in the chain can provide the allocation, a new **TemplateAllocator** is constructed and added to the chain.  If a **NodeAllocator** is provided, it will be used to allocate and store the new **TemplateAllocator** objects.  If the type of **NodeAllocator** is void, new **TemplateAllocator** objects will be allocated and managed by the **TemplateAllocator** objects themselves.  
  
The primary advantages of providing a **NodeAllocator** are:  
 1. The chained allocators can all be located close to each other, which greatly improves cache coherency.
 2. Restrictions on the **TemplateAllocator** are reduced:
   * **TemplateAllocators** are not required to be move-constructible
   * **TemplateAllocators** are not required to service both the desired allocation sizes and the node sizes
  
The primary advantages of NOT providing a **NodeAllocator** are:  
 1. A simpler system; only one allocator has to be specified rather than two.  
 2. Lower potential memory overhead  
  
The following examples will be improved when a couple more allocator types are available.
  
Usage Method #1 (with **NodeAllocator**):  
```cpp
using AllocatorTemplate = CorruptionGuardedAllocator<StackAllocator<1024>>;

using NodeSize = CascadingAllocatorNodeSize<AllocatorTemplate>;
using NodeAllocator = FreelistAllocator<NedAllocator, 8, 4, NodeSize::value>;

using MyAllocator = CascadingAllocator<AllocatorTemplate, NodeAllocator>;

MyAllocator allocator;
allocator.Allocate(128);
```
  
Usage Method #2 (without **NodeAllocator**):  
```cpp
using MyAllocator = CascadingAllocator<CorruptionGuardedAllocator<Heap<2048>>>;

MyAllocator allocator;
allocator.Allocate(128);
```

---

### In Development

1. Bucketizer - Similar to a `LinearSegregatorAllocator`, but the threshold values are auto-set.
2. BitmappedBlockAllocator - A basic heap-like allocator.

---

## STL Containers/Allocators

*In development*

# Factories/Lifetime Management

*In development*