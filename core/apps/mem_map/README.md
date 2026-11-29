# Memory Map

A memory map maps addresses to memory spaces.  A memory space could be
a register, device, region, or any other memory-mapped space.  This
memory maps supports fields, registers, memories, memory regions, and
memory views.  A region is a contiguous portions of a larger memory
space. A view is a pseudo-object that presents an alternative way to
access a memory space. A view can overlaps other memory spaces. Often
memory spaces represent a physical structure, such as a device.

Memory spaces are organized hierarchically.  Sibling spaces cannot
overlap, except for views.  A view can arbitrarily overlap anyt of its
siblings.  Memory spaces can contain subordinate spaces.  E.g., a
space can contain registers which, in turn, can contain fields.
Registers can only contain fields, and fields cannot contain any
subordinate spaces.

A memory map is a map of addresses to devices and memory elements. The
library models a memory map as a tree hierarchy of typed
spaces. Everything inherits from the abstract base class mem_space,
which holds an offset, size, and computed absolute address. The five
concrete types are:

  * `REGION` — a container. Can hold registers, memories, sub-regions,
    and views. This is typically your root node and represents a
    contiguous address range.

  * `REGISTER` — a fixed-size register at a byte offset within its
    parent. Can only contain FIELDs.

  * `FIELD` — a bit range within a register. Its offset and size are
    in bits, not bytes. Leaf node — no children.

  * `MEMOR`Y — a raw memory block at a byte offset. Leaf node — no
    children.

  * `VIEW` — like a region, but it intentionally shares its parent's
    base address. Two views at the same level are allowed to overlap
    each other, which is how you model aliased or banked address
    spaces.

## API

You create your own memory spaces by deriving classes from the set of
space types available.  You can create a memory, for example by
deriving from mem_memory.  The hierarchy is built by having each class
creating subordinate spaces.

The constructors for each type of space are the same:

```
function new(string name, mem_space_t parent, addr_t _offset, mem_size_t _size);
```

The constructor supplies the space's name, parent, offset from the
parent, and size in bytes.  The topmost object, typically a system or
subsystem (but not necessarily), has no parent (i.e., a parent of
null) and an offset of 0.  Each space has a set of add_*() functions
for adding subordinate spaces.

```
function bit check_child(mem_space_t child);
function void add_register(string name, addr_t _offset, mem_size_t _size);
function void add_memory(string name, addr_t _offset, mem_size_t _size);
function void add_region(string name, addr_t _offset, mem_size_t _size);
function void add_view(string name, addr_t _offset, mem_size_t _size);
```

Not all spaces have the same set of add_*() functions as some
subordinate spaces are illegal.  E.g., registers can only have
subordinate fields, and fields cannot have subordinate spaces, as
previously mentioned.

## Address Calculation

When you call calculate_and_check() on the root, it walks the tree and
computes each node's absolute address:

FIELD: addr = offset (bit position, not byte)
VIEW: addr = parent's base addr (same as parent — that's the whole point)
Everything else: addr = parent_base + offset

It then runs overlap checks — siblings cannot overlap unless they're
VIEWs.

Once the hierarchy has been established, call calculate_and_check()
from the topmost space.  This calculates the addresses of each space
based on size and offset information provided by the constructor
arguments.  It also invokes some consistency checking, such as making
sure that there are no inappropriate overlaps.

You can locate the space or spaces where an address resides by calling
find_addr() from the topmost space.  this will traverse the hierarchy
to locate the space that contains the specified address.  It's
possible that one address can be contained in multiple spaces.  The
function find_addr_all() returns a list of zero or more spaces where
the address resides.

Finally, dump() traverses the hierarchy and prints a single line
summary of each space.

Basic Usage Pattern

1. Create a root region

```
mem_region #(32) root = new("chip", null, 0, 'h1_0000_0000);
```

2. Add sub-regions

```
root.add_region("periph", 'hFF00_0000, 'h0100_0000);
root.add_memory("dram",   'h0000_0000, 'h8000_0000);
```

3. Add registers inside a region

```
mem_region #(32) periph = ...; // get handle to periph
periph.add_register("ctrl", 'h00, 4);
periph.add_register("status", 'h04, 4);
```

4. Add fields inside a register

```
mem_register #(32) ctrl = ...; // get handle to ctrl
ctrl.add_field("enable", 0, 1);   // bit 0
ctrl.add_field("mode",   1, 3);   // bits 3:1
```

5. Calculate addresses and validate

```
root.calculate_and_check();
```

6. Search by address

```
mem_space#(32)::list_t hits = root.find_addr('hFF00_0004);
mem_space#(32)::list_iterator_t iter = new(hits);
iter.first();
while (!iter.at_end()) begin
  $display("%s", iter.get().to_str());
  iter.next();
end
```

7. Dump the whole map (for debugging)

```
root.dump();
```

## Implementation

Mem_space is derived from svx::tree.  This provides the mem_space
hierarchy will all the funftionality of trees, including nameing,
retrieving children, as well as marking and unmarking. You can locate
a space by pathname using `find()`.

Deque#() is used to represent lists of children. The list of spaces
returned by `find_all() `is also a `deque#()`.  A typedef is avaiable for
an iterator that can be used to traverse the deques.

```
mem_space::iterator_t iter;
```

## Key Design Points

The base class mem_space is derived from tree in the SVX library.
SVX's tree provides all the hierarchy operations.

The `ADDR_SIZE` parameter represents the number of bits in the
addresses for all addresses in this address space.

The list of childre for each tree node is stored in a deque#()
structure, which is a generalied queue.

`Find_addr()` returns only leaf objects (registers and memories). This
is useful when you want to know exactly what is at an
address. Find_addr_all() returns every node in the hierarchy that
contains the address, from root down to leaf — useful for
understanding the full context.

The size type mem_size_t is one bit wider than addr_t intentionally —
so a space can express a size of 2^ADDR_SIZE (the full address space)
without overflow.

Error conditions (zero-size spaces, wrong parent/child types,
overlapping siblings) are caught at construction and during
calculate_and_check(), and flagged with has_error. Errors propagate
upward to the parent automatically.


