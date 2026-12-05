

# Computer Architecture — Cache Memory and Memory Interleaving

**Written Exam Preparation | 10-Mark Answer**

The following answers are written in a formal examination style, with clear definitions, technical explanations, examples, and appropriate terminology.

## Q1. If a 64 KB Unified Cache is split into a 32 KB Instruction Cache and a 32 KB Data Cache, does the total cache memory increase? Why do we split it?

**Answer:**

No, the total cache memory does not increase. The total cache capacity remains 64 KB.

\[
64\text{ KB}=32\text{ KB (I-Cache)}+32\text{ KB (D-Cache)}
\]

A unified cache stores both instructions and data in a single cache, whereas a split cache uses two separate caches: Instruction Cache (I-Cache) and Data Cache (D-Cache).

**Reasons for splitting the cache:**

1. **Eliminates Structural Hazards:** The CPU can fetch instructions and access data simultaneously without competing for the same cache.
2. **Increases Memory Bandwidth:** Two independent caches allow instruction fetching and data access in the same clock cycle.
3. **Improves Pipeline Performance:** It reduces memory access conflicts in pipelined processors.
4. **Reduces Cache Interference:** Data operations cannot directly evict instructions from the Instruction Cache, and vice versa.

**Conclusion:** Splitting a unified cache does not increase its total capacity; it improves memory access efficiency and CPU pipeline performance.

## Q2. Which computer architecture uses Unified Cache and which uses Split Cache?

**Answer:**

Computer architecture can be classified into Von Neumann Architecture and Harvard Architecture based on how instructions and data are stored and accessed.

### 1. Von Neumann Architecture:

- Uses a common memory and shared communication path for both instructions and data.
- Traditionally follows a unified memory organization.
- Instruction fetching and data access may compete for the same memory resources.
- This limitation is known as the Von Neumann Bottleneck.

### 2. Harvard Architecture:

- Uses separate instruction memory and data memory.
- Provides independent paths for instruction fetching and data access.
- Allows simultaneous instruction and data access.

### 3. Modified Harvard Architecture:

- Commonly uses separate L1 Instruction Cache and L1 Data Cache.
- Uses unified L2 and L3 caches in many modern processors.
- Combines the advantages of Harvard and Von Neumann organizations.

**Conclusion:** Von Neumann architecture traditionally uses unified memory, while Harvard architecture uses separate instruction and data memories. Modern processors commonly use a Modified Harvard architecture with split L1 caches and unified lower-level caches.

## Q3. What is the main disadvantage of splitting a 64 KB Unified Cache into two 32 KB caches?

**Answer:**

The main disadvantage of splitting a unified cache is inflexible capacity allocation.

In a split cache, the Instruction Cache and Data Cache have fixed capacities. They cannot freely share unused space.

**Example:**

Suppose a program requires:

- 8 KB for instructions.
- 48 KB for data.

In a split cache:

- I-Cache capacity = 32 KB.
- D-Cache capacity = 32 KB.
- The Data Cache cannot hold all 48 KB of required data.
- Meanwhile, 24 KB of the Instruction Cache remains unused.

Therefore, the Data Cache may experience more capacity misses.

In contrast, a 64 KB unified cache can dynamically allocate its space between instructions and data. In this example, it can accommodate the required 56 KB, assuming the blocks are cacheable and the access pattern permits retention.

**Conclusion:** A split cache may increase capacity misses for unbalanced workloads because unused space in one cache cannot be utilized by the other.

## Q4. Does splitting a cache or dividing it into sets change the total number of Tag bits or Valid bits?

**Answer:**

Yes. Splitting a cache can change the total number of Tag bits, while the total number of Valid bits generally remains unchanged if the number of cache blocks remains the same.

**Example:**

Consider a 64 KB Direct-Mapped Cache with a 64-byte block size.

**Number of cache blocks:**

\[
\frac{64\times1024}{64}=1024
\]

Now, divide it into two 32 KB Direct-Mapped caches.

**Each cache contains:**

\[
\frac{32\times1024}{64}=512\text{ blocks}
\]

**Comparison:**

| Feature | Unified Cache | Split Cache |
|---|---:|---:|
| Total capacity | 64 KB | 64 KB |
| Number of blocks | 1024 | 1024 |
| Index bits | 10 | 9 per cache |
| Tag bits | \(T\) | \(T+1\) per block |
| Valid bits | 1024 | 1024 |

Since each split cache contains half the number of blocks, the index requires one fewer bit. Therefore, each block requires one additional Tag bit.

**Additional Tag storage:**

\[
1024\times1=1024\text{ bits}
\]

**Conclusion:** Data capacity and total Valid bits remain unchanged, but total Tag storage increases by 1024 bits in this example. Actual tag size depends on the physical address width and cache organization.

## Q5. How does a Split Cache solve a Structural Hazard in a 5-stage RISC pipeline?

**Answer:**

A Structural Hazard occurs when multiple instructions require the same hardware resource at the same time.

A typical 5-stage RISC pipeline consists of:

1. **IF (Instruction Fetch):** Fetches an instruction from memory.
2. **ID (Instruction Decode):** Decodes the instruction.
3. **EX (Execute):** Performs arithmetic or logical operations.
4. **MEM (Memory Access):** Reads or writes data memory.
5. **WB (Write Back):** Writes the result into a register.

### Problem with Unified Cache:

Suppose Instruction 1 is in the MEM stage while Instruction 4 is in the IF stage.

- Instruction 1 needs to access memory for data.
- Instruction 4 needs to fetch the next instruction.
- Both require the same unified memory resource.
- This creates a Structural Hazard and may force the pipeline to stall.

### Solution using Split Cache:

With separate I-Cache and D-Cache:

- Instruction 4 fetches instructions from I-Cache.
- Instruction 1 accesses data through D-Cache.
- Both operations happen simultaneously.

### Pipeline access example

| Cache | Pipeline Stage | Operation |
|---|---|---|
| I-Cache | IF | Instruction 4 fetches instruction |
| D-Cache | MEM | Instruction 1 accesses data |

**Simultaneous memory access**

**Conclusion:** Split caches eliminate this particular memory-access Structural Hazard by providing independent instruction and data access paths, improving pipeline efficiency and reducing unnecessary stalls.

## Q6. Instead of splitting into I-Cache and D-Cache, what happens if we divide a 64 KB cache into 2-way or 4-way sets?

**Answer:**

Dividing a cache into 2-way or 4-way sets is known as Set-Associative Mapping.

The total cache capacity remains 64 KB, but the organization of cache blocks changes.

### 1. 2-Way Set-Associative Cache:

- Each set contains two cache lines.
- A memory block can be placed in either of the two lines in its assigned set.
- It reduces conflict misses compared to Direct-Mapped Cache.
- Requires a replacement policy when both lines are occupied.

### 2. 4-Way Set-Associative Cache:

- Each set contains four cache lines.
- A memory block can be placed in any one of the four lines in its assigned set.
- Provides more placement flexibility.
- Usually reduces conflict misses further.
- Requires more complex replacement logic.

**Example:**

For a 64 KB cache with a 64-byte block size:

**Total cache blocks:**

\[
\frac{64\times1024}{64}=1024
\]

| Mapping | Number of Sets | Blocks per Set |
|---|---:|---:|
| Direct-Mapped | 1024 | 1 |
| 2-Way | 512 | 2 |
| 4-Way | 256 | 4 |

### Hardware Complexity:

- 2-way cache requires two parallel tag comparisons per access.
- 4-way cache requires four parallel tag comparisons per access.
- Replacement policies such as LRU (Least Recently Used) require additional hardware.

**For exact LRU:**

- 2-way: 1 bit per set.
- 4-way: 5 bits per set.

**Conclusion:** Set-associative mapping improves cache flexibility and reduces conflict misses without increasing total data capacity, but it increases hardware complexity and replacement overhead.

## Q7. If a 16 GB Main Memory (RAM) is split into four banks of 4 GB each (Memory Interleaving), does RAM size increase? Why is it done?

**Answer:**

No, the total RAM capacity does not increase. It remains 16 GB.

\[
16\text{ GB}=4\times4\text{ GB}
\]

Dividing main memory into multiple independent banks is known as Memory Interleaving.

Each bank can perform memory operations independently, allowing multiple memory accesses to overlap.

### Why is Memory Interleaving used?

1. **Increases Memory Bandwidth:** Multiple banks allow overlapping memory operations.
2. **Improves Access Efficiency:** Consecutive memory addresses can be distributed across different banks.
3. **Speeds Up Block Transfers:** Multiple words or cache blocks can be transferred more efficiently.
4. **Reduces Memory Waiting Time:** While one bank is busy, another bank may serve a different request, depending on the memory controller and bank availability.

**Example:**

Suppose four consecutive memory addresses are distributed as follows:

| Memory Address | Bank |
|---|---|
| Address 0 | Bank 0 |
| Address 1 | Bank 1 |
| Address 2 | Bank 2 |
| Address 3 | Bank 3 |

The memory controller can access different banks in an overlapping manner.

**Conclusion:** Memory Interleaving does not increase RAM capacity. It improves memory performance by distributing memory accesses across multiple independent banks.

## Q8. Why is L1 Cache split (I-Cache + D-Cache), whereas L2 and L3 caches are usually Unified?

**Answer:**

L1, L2, and L3 are different levels of cache memory designed to balance speed, capacity, and performance.

### 1. L1 Cache (Split Cache):

- Located closest to the CPU core.
- Usually divided into Instruction Cache (I-Cache) and Data Cache (D-Cache).
- Provides very low-latency access.
- Allows simultaneous instruction fetching and data access.
- Reduces Structural Hazards in the CPU pipeline.

### 2. L2 Cache (Unified Cache):

- Usually larger than L1.
- Stores both instructions and data.
- Provides additional storage when data is not found in L1.
- Allows flexible capacity sharing between instructions and data.

### 3. L3 Cache (Unified Cache):

- Usually larger than L2.
- Often shared among multiple CPU cores.
- Stores both instructions and data.
- Helps reduce expensive accesses to main memory.

**Comparison:**

| Feature | L1 Cache | L2 Cache | L3 Cache |
|---|---|---|---|
| Organization | Usually split | Usually unified | Usually unified |
| Capacity | Smallest | Larger | Largest |
| Speed | Fastest | Slower than L1 | Slower than L2 |
| Location | Closest to CPU core | Near CPU core | Often shared |
| Main Purpose | Fast instruction/data access | Reduce L1 misses | Reduce L2 misses and RAM access |

### Why this design?

L1 prioritizes minimum latency and simultaneous instruction/data access because it directly supports the CPU pipeline. L2 and L3 prioritize larger capacity and flexible space utilization, so unified organization is generally preferred.

**Conclusion:** Modern processors commonly use split L1 caches and unified L2/L3 caches to achieve a balance between high-speed CPU execution and efficient memory utilization.

## Important Formulas for the Written Exam

| Concept | Formula |
|---|---|
| Number of Cache Blocks | Cache Size / Block Size |
| Number of Sets | Number of Blocks / Associativity |
| Offset Bits | \(\log_2(\text{Block Size})\) |
| Index Bits | \(\log_2(\text{Number of Sets})\) |
| Tag Bits | Address Bits − Index Bits − Offset Bits |
| Total Valid Bits | Number of Cache Blocks × 1 |
| 2-Way LRU Bits | 1 bit per set |
| Exact 4-Way LRU Bits | 5 bits per set |

## Quick Revision — Important Differences

| Topic | Main Concept |
|---|---|
| Unified Cache | Instructions and data share one cache |
| Split Cache | Separate I-Cache and D-Cache |
| Von Neumann | Shared instruction/data memory organization |
| Harvard | Separate instruction/data memory organization |
| Modified Harvard | Split L1 with potentially unified lower-level caches |
| Structural Hazard | Multiple instructions compete for the same hardware resource |
| Set-Associative Cache | Multiple candidate cache lines per set |
| LRU | Replaces the least recently used cache line |
| Memory Interleaving | Distributes memory addresses across multiple banks |
| Cache Miss | Requested data is not found in the cache |

**Examiner's perspective:** For a 10-mark answer, prioritize the definition, working mechanism, a numerical example or diagram, advantages/disadvantages, and a short conclusion. For Q5, Q6, and Q7, a neat diagram can make the explanation substantially clearer. Also, remember that cache capacity and cache metadata (Tag, Valid and replacement bits) are different things.

