---
layout: essay
title: "Reading Systems for Machine Learning, Part 1 — From PyTorch to the GPU"
series: systems-for-machine-learning
part: 1
gpu_diagrams: true
description: "My first set of reading notes follows a pressure calculation from a line of Python to the hardware that runs it."
excerpt: "Follow one pressure conversion from NumPy to PyTorch and down to the GPU. Revisit cores, threads, CUDA, FP16 and BF16, memory bandwidth, and SIMD versus SIMT."
date: 2026-12-21
permalink: /blog/ml-systems-gpu-revision-guide/
eyebrow: "A mechanical engineer’s reading notes"
essay_subject: "ML systems"
topic: foundations
native_article: true
tags: [machine learning systems, GPU, CUDA, revision]
toc:
  - {id: numbers, title: "Bits, precision, and range"}
  - {id: threads, title: "Cores and threads"}
  - {id: cuda, title: "What CUDA adds to C++"}
  - {id: tensors, title: "Where tensors live"}
  - {id: frameworks, title: "PyTorch, cuDNN, and JAX"}
  - {id: memory, title: "Registers, HBM, and bandwidth"}
  - {id: parallel, title: "Why the SIMD loop looks sequential"}
  - {id: recall, title: "Check your understanding"}
---

Coming from mechanical engineering, I knew how to convert a pressure in pascals to bar. What I couldn’t explain was what happens when I ask PyTorch to do that conversion on a graphics processing unit (GPU). Where do the readings go? How can a GPU run 10,000 threads with fewer cores than threads? And why does a loop that looks sequential show up in a section about parallelism?

I’m reading *Systems for Machine Learning* by Mythili Vutukuru and Saksham Rathi and writing down my understanding as I go. Part 1 starts with the introduction and follows my questions into the book’s discussion of parallel programming. [Book companion repository](https://github.com/mythilivutukuru/SysMLBook)

Suppose a simulation divides a fluid domain into small regions called mesh cells. It gives us one pressure per cell. To convert pascals to bar, we divide each reading by `100_000`. I can convert the pressure in cell 42 before I know anything about cell 43. That independence is what lets us do many conversions in parallel.

## Bits, precision, and range
{: #numbers}

A bit has two possible values, so 2, 3, and 4 bits give 4, 8, and 16 patterns. In general, `n` bits give `2ⁿ` patterns. If we spread those patterns evenly between 0 and 1, more patterns mean smaller gaps. With rounding to nearest, a value between two available points is stored as whichever is closer. Actual floating-point numbers have uneven spacing: the gaps grow as the numbers get larger.

Floating point is scientific notation in base 2. The **sign** records positive or negative. The **exponent** sets the scale and largely determines the range. The **fraction bits** control how finely we can distinguish nearby values at that scale.

{% include ml-systems/bits.html %}

FP16 and BF16 take the same space. FP16 gives finer precision where both formats can represent the values. BF16 has a wider range, similar to FP32’s. In a neural network, one **mixed precision** approach is to multiply weights and intermediate values stored in BF16 and accumulate the products in FP32. The extra precision in the running sum helps keep small contributions from disappearing during repeated rounding. A billion stored values take 4 GB in FP32 or 2 GB in BF16, counting the values alone.

## Cores and threads
{: #threads}

I found it easier to separate cores and threads by thinking of a machine shop. A **CPU core** resembles a general-purpose workstation that can follow its own sequence of instructions. A **CUDA core** resembles one arithmetic tool on a machine whose controller serves many tools. A **GPU thread** is one execution of a procedure, with its own input index and intermediate values. In the shop it’s an individual work order.

If I launch 10,000 threads for 10,000 cells, thread 42 can read `pressure[42]` and write `result[42]`. Thread 43 follows the same instructions for its own cell. The GPU schedules groups of threads and reuses the hardware as it works through them. The number of threads describes how I divided up the work. The number of cores describes hardware resources. [CUDA programming model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

## What CUDA adds to C++
{: #cuda}

**CUDA** is NVIDIA’s platform for programming its GPUs. **CUDA C++** extends C++ with features for writing and launching GPU work. One source file can have CPU code and a **kernel**, which is a function that runs on the GPU. The CPU part is often called **host code**.

```cpp
// Ordinary C++. A CPU call such as add(3, 5) returns 8.
int add(int a, int b) { return a + b; }

// CUDA C++. One GPU thread adds and stores the answer.
__global__ void add_gpu(int a, int b, int* out) { *out = a + b; }

// Inside host code, assuming d_result points to allocated GPU memory:
// add_gpu<<<1, 1>>>(3, 5, d_result);
```

The `+` is ordinary C++. `__global__` marks the GPU kernel and `<<<1, 1>>>` launches one **block**, or group of threads, with one thread in it. For pressures, the same pattern becomes a kernel launched with many threads:

```cpp
__global__ void to_bar(const float* pa, float* bar, int count) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < count) {
        bar[i] = pa[i] / 100000.0f;
    }
}
```

The index is the block number times the number of threads per block, plus the thread’s position in its block. A CPU launch of `to_bar<<<4, 256>>>(d_pa, d_bar, 1000)` creates 1,024 threads for 1,000 cells. Indices 1,000 through 1,023 skip the body. The CPU uses CUDA library functions such as `cudaMalloc` to reserve GPU memory and `cudaMemcpy` to copy data. [Writing CUDA kernels](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html)

{% include ml-systems/threads.html %}

I keep the build tools separate in my notes. `nvcc` compiles CUDA C++ source. `gcc` is the compiler command commonly used for C and `g++` for ordinary C++. **CMake** reads a project description and can generate build rules for **Make**, which follows those rules and invokes the configured compiler.

## Where tensors live
{: #tensors}

I can describe the same readings by their **shape**, their **library**, and their **device**. A one-dimensional array of pressures is a tensor in the mathematical sense. A regular NumPy array lives in CPU memory. A PyTorch tensor can live in CPU or GPU memory. PyTorch model weights can already be CPU tensors before they’re moved to the GPU.

```python
import numpy as np
import torch

readings = np.array([100_000, 250_000, 90_000], dtype=np.float32)
pressure_cpu = torch.from_numpy(readings)  # Shares the CPU data
pressure_gpu = pressure_cpu.to("cuda")    # Copies it to an NVIDIA GPU
pressure_bar = pressure_gpu / 100_000     # Computes on the GPU
result_cpu = pressure_bar.cpu()           # Copies back to a PyTorch CPU tensor
result_np = result_cpu.numpy()            # Use the result as a NumPy array
```

{% include ml-systems/transfer.html %}

The expected values are `1.0`, `2.5`, and `0.9` bar. `.cpu()` is enough for another PyTorch operation on the CPU. I’d use `.numpy()` to feed an existing NumPy analysis script, pass data to a tool that expects an array, or save it in NumPy’s `.npy` format. For a tensor tracked for gradients, `.detach().cpu().numpy()` exports its values outside that tracking. [PyTorch tensor to NumPy conversion](https://docs.pytorch.org/docs/stable/generated/torch.Tensor.numpy.html)

Transfers take time. If I only need the maximum pressure on the CPU, I can keep the intermediate results on the GPU and use `pressure_bar.max().item()` to bring back one number. For a small array already on the CPU and a single cheap operation, the cost of moving it can outweigh the GPU’s arithmetic advantage.

## PyTorch, cuDNN, and JAX
{: #frameworks}

When Python reaches `pressure_gpu / 100_000`, PyTorch sees that the input is on the GPU and selects a GPU implementation. It can use its own kernel for the division. For some neural network operations, such as a **convolution**, which applies a small filter across an input, PyTorch can use **cuDNN**, NVIDIA’s library of tuned deep-learning operations. CUDA provides the tools for launching the GPU work. PyTorch also provides **automatic differentiation**, which computes how changing model weights affects the training error.

**JAX** is another Python tool for numerical computation and automatic differentiation. It emphasizes writing functions and transforming them. One transformation, `vmap`, takes a function for one item and makes a version that applies across a batch. PyTorch supports the same idea.

```python
import jax
import jax.numpy as jnp
import torch

def to_bar(pa):
    return pa / 100_000

readings = [100_000.0, 250_000.0, 90_000.0]
torch_bar = torch.vmap(to_bar)(torch.tensor(readings))
jax_bar = jax.vmap(to_bar)(jnp.array(readings))
```

Here `jnp` is JAX’s NumPy-style array library, imported as `import jax.numpy as jnp`. Either library can divide an entire array directly. `vmap` becomes useful when the function for one item has several steps and I want to reuse it across a batch. Batching and device placement are separate choices. [JAX `vmap` documentation](https://docs.jax.dev/en/latest/_autosummary/jax.vmap.html)

## Registers, HBM, and bandwidth
{: #memory}

| Term | What it holds or measures |
|---|---|
| **System RAM** | Data and programs in use by the CPU. A regular NumPy array usually lives here. |
| **GPU memory (VRAM)** | Data on the GPU, such as weights, inputs, and outputs. **High Bandwidth Memory (HBM)** is one technology used to provide GPU memory. |
| **Cache** | Fast storage that can keep copies of values for reuse near the processor. |
| **Register** | A small storage location inside a processor that holds a value an instruction can use directly, such as a thread’s running sum. |
| **Memory bandwidth** | The rate at which bytes can move. At a sustained 100 GB/s, transferring 1 GB takes about 10 ms. |

In matrix multiplication, a value in one row can be reused to calculate several output columns. The GPU can read pieces of a matrix, reuse those pieces, and keep partial sums in registers. If supplying bytes from GPU memory sets the speed, the calculation is **memory-bound**. If arithmetic sets the speed, it’s **compute-bound**. The same number of arithmetic operations can take less time when the inputs are reused and fewer bytes must be moved.

{% include ml-systems/sum.html %}

GPU hardware also specializes by operation. **CUDA cores** handle general arithmetic. **Tensor Cores** accelerate matrix multiply-and-add operations. **Special Function Units (SFUs)** speed up mathematical building blocks such as exponentials. An operation such as sigmoid can use an exponential along with ordinary arithmetic. A PyTorch tensor is the data being operated on. A Tensor Core is a piece of hardware.

## Why the SIMD loop looks sequential
{: #parallel}

**SIMD** means *Single Instruction, Multiple Data*. In the CPU example, a 256-bit vector register holds eight 32-bit floats. The code loads eight values from each input array and uses one vector instruction to add eight matching pairs. The `for` loop advances by **eight elements**, so with 16 elements it visits indices 0–7, then 8–15.

{% include ml-systems/simd.html %}

What confused me was the `i += 8`. It tells me which group the loop visits next. To see the parallelism, I have to look at what happens **inside** that iteration. One add instruction produces all eight sums, each from its own pair of inputs.

**SIMT** means *Single Instruction, Multiple Threads*. For the GPU version I write `c[i] = a[i] + b[i]` for one thread, then launch threads with different indices. If I launch one block of 64 threads on an NVIDIA GPU, the GPU groups them into two **warps**, groups of 32 threads. An instruction can do the same operation for the active threads in a warp, each using its own values. If an `if` sends threads in one warp down different paths, the GPU can run those paths with different subsets of threads active. This is called **branch divergence**. [CUDA SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html)

{% include ml-systems/warps.html %}

## Check your understanding
{: #recall}

1. **Two 16-bit formats.** Which would I choose for wider range? BF16. FP16 gives finer precision within the range they share.
2. **1,024 threads for 1,000 cells.** What should thread 1,000 do? Skip the calculation. The valid indices end at 999.
3. **Two CPU steps.** What does `.cpu()` give me? A PyTorch CPU tensor. `.numpy()` gives me a NumPy array when my next tool needs one.
4. **A loop that steps by eight.** Where is the parallelism? Inside the vector add, across the eight pairs in each iteration.
5. **One number to report.** Where should I compute the maximum if the pressure tensor is already on the GPU? On the GPU, then bring back the maximum alone.
