# parallel-programming

## Parallel & Distributed Programming with Python

Amdahl's Law, threads, locks, multiprocessing, asyncio, deadlocks, MapReduce, and pipelines.

> **Copyright & Open License:** All text, Python code, exercises, and generated figures in this repository are **newly authored original works** prepared for open public release. No third-party textbook text, publisher figures, vendor lab manuals, or student records are included.
> - Code: **MIT License** · Narrative & diagrams: **CC BY 4.0**
> - Web Lecture Notes: [https://qradiomics.com/courses/parallel-programming/#lecture-notes](https://qradiomics.com/courses/parallel-programming/#lecture-notes)
> - *Historical curriculum reference: VSU CSCI 471 (Fall 2021)*


### Module 1 — Concurrency & Threads

| Chapter | What you learn |
|---|---|
| [Concurrency Foundations](Chapter01_Concurrency_Foundations.ipynb) | Concurrency vs parallelism, GIL, Amdahl's Law |
| [Threading & Locks](Chapter02_Threading_and_Synchronization.ipynb) | `SafeCounter`, `Lock`, thread-safe `Queue` |
| [Concurrent I/O & Futures](Chapter03_Concurrent_IO_and_Futures.ipynb) | `ThreadPoolExecutor` speedup & timeouts |
| [Deadlocks & Semaphores](Chapter06_Deadlocks_and_Semaphores.ipynb) | Consistent lock ordering & bounded throttling |

### Module 2 — Processes & Pipelines

| Chapter | What you learn |
|---|---|
| [Multiprocessing & IPC](Chapter04_Multiprocessing_and_IPC.ipynb) | CPU-bound `multiprocessing.Pool` bypassing GIL |
| [Parallel Sort & Pipelines](Chapter08_Parallel_Merge_Sort_and_Pipeline.ipynb) | Chunked merge sort & bounded 2-stage queue |

### Module 3 — Async & Distributed Patterns

| Chapter | What you learn |
|---|---|
| [Async Programming (`asyncio`)](Chapter05_Async_Programming.ipynb) | Coroutines, `async`/`await`, `asyncio.gather` |
| [MapReduce Pattern](Chapter07_MapReduce_Pattern.ipynb) | Map → shuffle → reduce word count |

## Running the notebooks

**Google Colab is the primary target.** Click any badge below to open and run directly in your browser with no local setup.

| Chapter | |
|---|---|
| Module 1: Concurrency Foundations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter01_Concurrency_Foundations.ipynb) |
| Module 1: Threading & Locks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter02_Threading_and_Synchronization.ipynb) |
| Module 1: Concurrent I/O & Futures | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter03_Concurrent_IO_and_Futures.ipynb) |
| Module 1: Deadlocks & Semaphores | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter06_Deadlocks_and_Semaphores.ipynb) |
| Module 2: Multiprocessing & IPC | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter04_Multiprocessing_and_IPC.ipynb) |
| Module 2: Parallel Sort & Pipelines | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter08_Parallel_Merge_Sort_and_Pipeline.ipynb) |
| Module 3: Async Programming (`asyncio`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter05_Async_Programming.ipynb) |
| Module 3: MapReduce Pattern | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/parallel-programming/blob/main/Chapter07_MapReduce_Pattern.ipynb) |

Local execution:

```bash
git clone https://github.com/choilab-jefferson/parallel-programming.git
cd parallel-programming
pip install -r requirements.txt
jupyter lab
```
