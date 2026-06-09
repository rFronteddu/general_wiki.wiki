Frameworks like PyTorch’s DistributedSampler will coordinate workers such that
each process gets a unique slice of data per epoch. This aligns well with the goal of
sharding the data over multiple cluster nodes.

When training with images, avoid storing millions of individual image
files since this will lead to lots of random seeks all over the disk. Consider, instead,
storing them in a few large binary (e.g., Arrow, TFRecord, or Parquet) files, database
files, WebDataset tar files, or equivalents. In these cases, each file contains many con‐
catenated samples, which is ideal.

you should batch your reads into larger contiguous chunks or use a highlevel dataset API (e.g., TFRecordDataset or PyTorch’s IterableDataset and Data
Loader with configurable prefetch sizes).

If your access pattern still must be random, issue multiple reads in parallel using
either threads calling pread() or Linux’s asynchronous I/O interfaces like io_uring.
With features like preregistered buffers and polling, io_uring allows submitting
batches of I/O requests with minimal kernel overhead. 

XFS is common on
Linux NVMe servers. You should mount it with noatime to eliminate costly accesstime updates on each read. For networked storage services like Amazon EFS, make
sure your EFS filesystem is in Max I/O performance mode for the highest aggregate
throughput. If you need consistent bandwidth, you can switch from the default Burst‐
ing throughput mode to Provisioned throughput. 

## Tuning NVMe and Filesystem for Throughput
Modern Linux uses a multiqueue block I/O scheduler, blk-mq, that spreads I/O across
the CPU cores. For fast NVMe SSDs, you might need to tune the queue depths and
number of submission queues. Usually the defaults are fine, but if you know that your
workload is heavily sequential, you might use the “none” I/O scheduler.

Another tuning aspect is read ahead. The kernel will automatically read ahead extra
data when it detects sequential reads. You can see the read ahead setting in /sys/
block/<device>/queue/read_ahead_kb. For example, by default it is likely set to 128
KB. If you are streaming large files, increase this to a few MB. 

The Linux page cache will automatically cache recently read data into RAM from
disk. For large datasets, you might exceed the available RAM and thrash the cache.
But for moderately large datasets, warm caches can greatly speed up training.

Be sure to use multiple workers in data loading (e.g., PyTorch’s DataLoader(num_
workers=N)). 

Too few workers and the GPU will be idle. Too many workers and their threads will
start contending for available CPU cores and I/O bandwidth. Monitor CPU usage
and disk throughput. Ideally, you want near 100% utilization of disk throughput and
some headroom on CPU

## Using NVIDIA GDS
GDS is a feature that allows GPUs to read data directly from storage devices, or
through the network storage stack, without creating extra copies in CPU memory. (Note: the CPU still config‐
ures and orchestrates the I/O.)

## Checkpointing GPU State with cuda-checkpoint
ou can checkpoint GPU state on Linux using NVIDIA’s cuda-checkpoint utility
together with a CPU process checkpoint tool such as Checkpoint/Restore in User‐
space (CRIU). cuda-checkpoint suspends CUDA inside a running process, waits for
submitted work to complete, copies device memory to host allocations managed by
the driver, and releases GPU resources. This way, a CPU-side checkpointer can snap‐
shot the process

You should profile with Nsight Systems markers around the
lock and checkpoint calls to verify actual time spent during the suspend phase.

It’s important to note that this path is orthogonal to framework-level model check‐
points (e.g., PyTorch checkpoints). CUDA checkpoints are useful for fault tolerance,
preemption, and migration of long-running training and inference jobs.
Unlike data ingestion with GDS, the checkpoint path does not DMA directly from
GPU memory to storage. Instead, the device memory image is first brought into host
memory by the driver during suspend. CRIU then persists that process memory to
the checkpoint image. Use this to complement, not replace, your framework’s statedict or sharded checkpoint files

## Measuring GDS with gdsio
NVIDIA provides a tool called gdsio, installed under /usr/local/cuda/gds/tools
by default, to benchmark GDS throughput between disk and GPU. 

## DeepSeek’s Fire-Flyer File System
DeepSeek created a custom, open source filesystem called Fire-Flyer File System
(3FS) from the ground up. It was born out of their observation that AI workloads
perform massive numbers of random reads.

3FS consists of four key components: cluster manager, metadata service, storage ser‐
vice, and client. These are interconnected over an RDMA-capable fabric like Infini‐
Band or RoCE to minimize CPU involvement and host-side copies.

3FS shows how rethinking the storage layer can remove the last bits of I/O bottle‐
necks. Building your own filesystem is an advanced technique that requires a lot of
upfront investment and ongoing maintenance. Instead, it’s more likely that you will
start with an existing distributed filesystem or object store. Let’s discuss these next.

## Distributed, Parallel Filesystems and Object Stores
When training on multiple nodes, a common setup is to use a shared filesystem like
an NFS server, or a parallel filesystem like Lustre, GPFS, Ceph, etc. With these sys‐
tems, all nodes can access the same dataset. While convenient, these filesystems can
become a bottleneck if not configured properly.

## Tuning, Replicating, and Compressing Data
Monitor the filesystem’s I/O during training, using tools like lmt for Lustre—or
vendor-specific monitoring tools. You’ll be looking to see if individual nodes in the
storage cluster are hot. If so, you need to identify why. The cause is most likely a
sharding issue in which many more reads/writes are ending up on a smaller number
of nodes.

Libraries like nvJPEG can decode images on GPU. Modern GPUs add an on-die
Decompression Engine supporting formats such as LZ4, Snappy, and Deflate to accel‐
erate moving and unpacking data into GPU memory. If you store compressed batches
on disk, Blackwell GPUs can decompress them in-pipeline using the Decompression
Engine. This frees SMs to run higher-value tasks such as compute kernels. You should
favor these compression formats for I/O bound workloads.

The key is still to
make sure that the decompression time does not replace I/O as the bottleneck, other‐
wise it likely isn’t worth the extra compression computations.

## Monitoring Storage I/O
tools include Linux iostat, iotop, nvme-cli, perf, and eBPF. In addition, you
can use vendor-specific utilities and dashboards to monitor queues, latencies, readahead effects, and cache hit ratios. These will help to show local NVMe device usage
and determine if you’re saturating network links when reading data from a NAS or
object store.

Also consider tools like Nsight Systems to trace I/O wait times and visualize overlap
with GPU kernels. Use the Nsight Systems option --trace=gds. This will capture
cuFile API activity and tracing on the timeline. You can also enable GDS cuFile
static tracepoints using /etc/cufile.json to see cuFile events in Nsight Systems.
Kernel-mode counters for NVMe peer-to-peer DMA paths are not exposed in Nsight
Systems and may not be available for all GDS stacks.

Another tool is NVIDIA’s Data Center GPU Manager (DCGM), which reports useful
GPU I/O statistics. Together, these GPU-specific tools complement host OS tools and
give a more complete picture of GPU starvation due to I/O.
In PyTorch, calling next(data_iterator) measures the total time your GPU sits idle
waiting for the next batch. 

DataLoader versus Python cost
Profile with num_workers=0 to see how long the Python loop and transforms
themselves take. This removes any background thread scheduling.
Host → Device copy cost
Measure only the device‐transfer time by inspecting the “Copy” lanes in Nsight
Systems to quantify how long staging data into GPU buffers actually stalls the
GPU. You can also wrap torch.cuda.Event around your .to("cuda") calls.

By comparing these two timings to your overall “GPU idle” time, you’ll know
whether to speed up your Python pipeline (e.g., add workers, simplify transforms) or
optimize the H2D transfer path (e.g., use pinned memory, increase interconnect
bandwidth, or switch to GDS).

## Tuning the Data Pipeline