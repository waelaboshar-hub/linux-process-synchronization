# Linux Process Synchronization & Race Condition Benchmark

A systems programming project in C (`counter_race.c`) that empirically demonstrates shared-memory race conditions and mutual exclusion using `fork()`, `mmap()`, and POSIX named semaphores (`sem_open`, `sem_wait`, `sem_post`) on Ubuntu Linux (CS330, Prince Sultan University).

## Overview
Multiple child processes concurrently increment a shared integer mapped via `MAP_SHARED | MAP_ANONYMOUS`. The program runs in two modes to measure the tradeoff between correctness and synchronization overhead:
* **`nosync` Mode:** Leaves the read-modify-write critical section unprotected, allowing natural CPU scheduling interleavings to cause lost updates.
* **`sync` Mode:** Protects each counter increment with a binary POSIX named semaphore, guaranteeing mutual exclusion and exact final counts.

## Key Experimental Findings (84 VMware Runs)
* **100% Data Integrity with Semaphores:** Across all **42 synchronized runs** (1 to 8 child processes, up to 2,000,000 total updates), the final counter matched the expected total with **zero lost updates**.
* **Race Condition Frequency:** In unsynchronized mode, **24 of 42 runs** suffered lost updates (up to **19.39%** mean loss at 6 processes), proving that `volatile` prevents compiler caching but does not provide atomicity.
* **Contention Overhead:** Amortized synchronization cost scaled from **0.0130 µs/update** (uncontended single process) to **0.2362 µs/update** under heavy multi-process contention on a 2-vCPU VM.

## Performance & Correctness Graphs
* **Timing by Process Count (Log Scale):**
  ![Timing by Process Count](images/G1.png)
* **Synchronization Overhead (%):**
  ![Synchronization Overhead](images/G2.png)
* **Workload Scaling Comparison (4 Workers):**
  ![Workload Scaling](images/G3.png)
* **Unsynchronized Lost Updates Across Batches:**
  ![Lost Updates](images/G4.png)

## Build & Run
Compile on Linux with GCC and POSIX threads/realtime flags:
```bash
gcc -O0 -Wall -Wextra -pthread src/counter_race.c -o counter_race
