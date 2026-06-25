if your kernel’s ALU utilization is low while its memory throughput is at
95% of peak, you are almost certainly memory-bandwidth bound. 

if ALU
utilization is near its maximum but memory throughput remains modest, the kernel
is compute bound: gain speed only by increasing arithmetic
throughput—typically by switching to lower-precision types (FP16, FP8, or FP4) and
moving work onto the faster Tensor Cores of the GPUs

If both ALU utilization and memory throughput are low, your kernel may be experi‐
encing long-latency operations, synchronization overhead, or simply insufficient par‐
allel work. This could indicate low instruction-level parallelism or that you haven’t launched enough threads to fully utilize the
GPU

You can frame this analysis using the Roofline model, which plots a kernel’s FLOPS
against its arithmetic intensity (FLOPS per byte of memory accessed). The roofline
defines a compute roof (the maximum FLOPS the GPU can sustain) and a memory
roof (the maximum memory bandwidth).

If your kernel’s FLOP/byte ratio falls below the hardware’s compute-to-memory ratio,
you are memory bound because you cannot supply data fast enough. If the ratio is
high but actual FLOPS remains far below peak, the kernel may be latency bound or
lacking sufficient ILP to saturate the compute units

In practice, always compare two key figures: your kernel’s memory throughput versus
the hardware’s peak memory bandwidth—as well as your kernel’s compute through‐
put versus the hardware’s peak FLOPS. Those comparisons will tell you whether your
next optimization should focus on memory access, compute work, or parallelism.
Let’s look at each of these next.

You can use Nsight Compute’s memory chart to see how much traffic goes to L2 ver‐
sus DRAM. A high L2 hit rate could alleviate global memory bottlenecks, which
means the kernel might actually be compute-limited despite performing heavy mem‐
ory accesses. The on-chip cache is servicing a lot of the memory accesses

On Blackwell, you can control L2 data persistence to keep critical
working sets resid