## Introduction
In this page, we list the possible optimizations that can be implemented.
## Optimizations
1. Decrease the number of kernel launches.
2. Use smarter copy kernels for sizes less than 4MB.
3. If the size of buffer is 32MB with AllReduce on 4 GPUs, instead of launching kernels kernels with 4MB chunk size, make it 8MB chunk size. Also, do the same for size more than numGPUs*4MB.
4. Get rid of rigid `CHUNK_SIZE`