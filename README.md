# RAM Latency Table

First-word latency estimates for common DDR4 and DDR5 kits. This is a comparison aid, not a complete measure of memory performance.

## Formula

```text
first-word latency (ns) = CAS latency x 2000 / transfer rate (MT/s)
```

Example: DDR5-6000 CL30 = 30 x 2000 / 6000 = 10.00 ns.

## Common kits

| Memory | CAS | First-word latency |
|---|---:|---:|
| DDR4-3200 | CL16 | 10.00 ns |
| DDR4-3600 | CL16 | 8.89 ns |
| DDR4-3600 | CL18 | 10.00 ns |
| DDR4-4000 | CL18 | 9.00 ns |
| DDR5-4800 | CL40 | 16.67 ns |
| DDR5-5200 | CL40 | 15.38 ns |
| DDR5-5600 | CL36 | 12.86 ns |
| DDR5-6000 | CL30 | 10.00 ns |
| DDR5-6000 | CL36 | 12.00 ns |
| DDR5-6400 | CL32 | 10.00 ns |
| DDR5-7200 | CL34 | 9.44 ns |

## Caveats
- Secondary and tertiary timings, rank, capacity, memory controller mode and platform all affect real latency and bandwidth.
- Higher transfer rate also raises bandwidth even when first-word latency is unchanged.
- Verify the XMP/EXPO profile is enabled; many kits boot at a slower JEDEC speed by default.
- Test stability after changing speed or timings, and compare the same workload before and after.

## Related tool
When checking whether memory, CPU or GPU is the limiting part of a build, the [PC Bottleneck Calculator](https://pcbottleneckcalc.net/) gives a quick starting estimate to verify with your own benchmarks.

Maintained by David Milan, tech researcher focused on PC hardware, CPU, GPU and RAM bottleneck research. Public contact: info@pcbottleneckcalc.com
