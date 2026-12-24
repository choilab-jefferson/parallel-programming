# parallel-programming

## Parallel & Distributed Programming with Python

A hands-on, notebook-based open course covering concurrency vs. parallelism, Amdahl's Law, threads, locks, queues, ThreadPoolExecutor, multiprocessing, and asyncio.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License**
> - Narrative & diagrams: **CC BY 4.0**
> - Course page: [https://qradiomics.com/courses/parallel-programming/](https://qradiomics.com/courses/parallel-programming/)
> - *Historical curriculum reference: VSU CSCI 471 (Fall 2021)*

| Chapter | What you learn |
|---|---|
| [1. Concurrency Foundations](Chapter01_Concurrency_Foundations.ipynb) | Concurrency vs parallelism, GIL, Amdahl's Law plot |
| [2. Threading & Synchronization](Chapter02_Threading_and_Synchronization.ipynb) | SafeCounter with Lock, producer-consumer Queue |
| [3. Concurrent I/O & Futures](Chapter03_Concurrent_IO_and_Futures.ipynb) | ThreadPoolExecutor simulated network I/O speedup |
| [4. Multiprocessing & IPC](Chapter04_Multiprocessing_and_IPC.ipynb) | CPU-bound multiprocessing.Pool bypassing the GIL |
| [5. Async Programming](Chapter05_Async_Programming.ipynb) | Coroutines, async/await, asyncio.gather |
| [6. Distributed Patterns & Deadlocks](Chapter06_Distributed_Patterns_and_Deadlocks.ipynb) | Lock ordering, Semaphore bounded concurrency, MapReduce |
| [7. Parallel Merge Sort & Pipelines](Chapter07_Parallel_Merge_Sort_and_Pipeline.ipynb) | Divide-and-conquer parallel sort, bounded queue pipeline |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| 1. Concurrency Foundations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter01_Concurrency_Foundations.ipynb) |
| 2. Threading & Synchronization | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter02_Threading_and_Synchronization.ipynb) |
| 3. Concurrent I/O & Futures | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter03_Concurrent_IO_and_Futures.ipynb) |
| 4. Multiprocessing & IPC | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter04_Multiprocessing_and_IPC.ipynb) |
| 5. Async Programming | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter05_Async_Programming.ipynb) |
| 6. Distributed Patterns & Deadlocks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter06_Distributed_Patterns_and_Deadlocks.ipynb) |
| 7. Parallel Merge Sort & Pipelines | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter07_Parallel_Merge_Sort_and_Pipeline.ipynb) |

Local execution is also supported:

```bash
git clone https://github.com/choilab-jefferson/parallel-programming.git
cd parallel-programming
pip install -r requirements.txt
jupyter lab
```
