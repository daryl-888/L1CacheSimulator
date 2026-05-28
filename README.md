# L1 Cache Simulator

A trace-based L1 data cache simulator written in C++. Given a memory access trace file, it simulates cache behavior and reports hit/miss statistics.

## Overview

Trace-based simulation replays a recorded sequence of memory accesses against a configurable cache model without running the original program. This lets you quickly evaluate how different cache configurations (size, associativity, block size, replacement policy) affect performance for a given workload.

## Cache Parameters

| Parameter | Description | Typical Values |
|---|---|---|
| Cache size | Total capacity in bytes | 16KB, 32KB, 64KB |
| Block size | Bytes per cache line | 32, 64, 128 |
| Associativity | Ways per set | 1 (direct), 2, 4, 8, full |
| Replacement policy | Eviction strategy | LRU, FIFO, Random |

## Trace File Format

Each line represents one memory access:

```
<R|W> <hex-address>
```

Example:
```
R 0x7fff5abc1234
W 0x00400020
R 0x7fff5abc1238
```

- `R` — load (read)
- `W` — store (write)
- Address is a 64-bit hex value

## Metrics Reported

- **Hits / Misses** — raw counts
- **Hit rate** — hits / total accesses
- **Miss rate** — misses / total accesses
- **MPKI** — misses per thousand instructions (requires instruction count in trace or as CLI arg)

## Project Structure

```
L1CacheSimulator/
├── src/
│   ├── main.cpp          # Entry point, argument parsing
│   ├── cache.h / .cpp    # Cache model (sets, ways, replacement policy)
│   ├── trace_reader.h    # Trace file parser
│   └── stats.h           # Hit/miss counters and reporting
├── traces/               # Sample trace files (.trace)
├── results/              # Output stats files
└── Makefile
```

## Build

Requires g++ with C++17 support.

```bash
make
```

Or manually:

```bash
g++ -std=c++17 -O2 -o cache_sim src/main.cpp src/cache.cpp
```

## Usage

```
./cache_sim [options] <trace_file>

Options:
  -s <size>       Cache size in bytes (default: 32768)
  -b <block>      Block size in bytes (default: 64)
  -a <ways>       Associativity / number of ways (default: 4)
  -r <policy>     Replacement policy: lru | fifo | random (default: lru)
  -i <count>      Total instruction count for MPKI calculation
  -h              Show this help message
```

### Example

```bash
./cache_sim -s 32768 -b 64 -a 4 -r lru traces/gcc.trace
```

Output:

```
Cache Configuration:
  Size:          32768 B (32 KB)
  Block size:    64 B
  Associativity: 4-way
  Sets:          128
  Policy:        LRU

Results:
  Accesses:  1,000,000
  Hits:        952,341  (95.23%)
  Misses:       47,659   (4.77%)
  MPKI:          47.66
```

## References

- Hennessy & Patterson, *Computer Organization and Design*
- [DineroIV cache simulator](http://pages.cs.wisc.edu/~markhill/DineroIV/) — classic trace-driven cache sim
