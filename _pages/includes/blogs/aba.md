---
permalink: /blogs/aba
title: "ABA & Memory Reclamation in Lock-Free Programming"
excerpt: ""
author_profile: false
---

In this blog, we will talk about lock-free programming and its notorious **ABA** and **Memory Reclamation** problems along with a few algorithms for dealing with them.

We will start with a brief introduction of lock-free programming and its core **Compare-And-Swap** (CAS) mechanism, followed by a naive implementation of lock-free stack illustrating the ABA and Memory Reclamation problems. Then we will explore three approaches: **Tagged Pointer**, **Hazard Pointer** and **Epoch-Based Reclamation**.

**What is lock-free**

Unlike traditional concurrent data structures and algorithms that use mutexes to protect critical sections, lock-free algorithms do not rely on explicit locks to coordinate access between threads.

However, "lock-free" does not simply mean "we don't use mutexes." More precisely, a lock-free algorithm guarantees that, even if some threads are delayed or suspended, **some thread** will always be able to make progress within a finite number of steps.

One of the fundamental mechanisms used to build lock-free algorithms is **Compare-And-Swap** (CAS). Its basic form is usually described as:

```cpp
bool compare_and_swap(memory_location, expected_value, new_value);
```

The underlying hardware guarantees that the comparison and conditional update happen atomically: 

1. if the value currently stored at `memory_location` is equal to `expected_value`, it replaces it with `new_value` and returns true.

2. Otherwise, the value at `memory_location` remains unchanged, the current value is stored back into `expected_value`, and the operation returns false.

Simple as it looks, CAS unlocks a whole universe of amazing programming techniques.

**Reference**

+ 