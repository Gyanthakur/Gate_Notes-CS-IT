# CPU scheduling: one workload, three policies

These are original practice problems for GATE CS, not past exam questions. Allow 10 minutes. Use one CPU, no I/O and zero context-switch overhead. Times are in milliseconds.

| Process | Arrival | CPU burst |
| --- | ---: | ---: |
| A | 0 | 7 |
| B | 2 | 4 |
| C | 4 | 1 |

## Try before reading the solutions

1. Under non-preemptive shortest job first (SJF), find the mean waiting time.
2. Under shortest remaining time first (SRTF), which process finishes first? How much does the mean waiting time fall compared with SJF?
3. Under round robin with a quantum of 3 ms, list the ready queue at time 6 just after requeuing B. Then find C's response time and the mean waiting time.
4. If each switch between different processes costs 0.5 ms, how long does the round-robin schedule now take? Do not charge for the first dispatch or the final exit.

## Worked solutions

Waiting time = completion − arrival − CPU burst. Response time = first start − arrival. A process can start immediately and still spend time waiting later.

### 1. Non-preemptive SJF

At time 0 only A is ready. It keeps the CPU until time 7, even though shorter jobs arrive. C then wins over B.

    0 — A — 7 — C — 8 — B — 12

A waits 0, B waits 8 − 2 = 6 and C waits 7 − 4 = 3. The mean is **3 ms**.

### 2. SRTF

At time 2, A has 5 ms left, so B takes over with 4 ms. At time 4, B has 2 ms left and C needs only 1 ms. Once C finishes, B has less work left than A.

    0 — A — 2 — B — 4 — C — 5 — B — 7 — A — 12

**C finishes first** at time 5. In A, B, C order the waiting times are 12 − 0 − 7 = 5, 7 − 2 − 4 = 1 and 5 − 4 − 1 = 0. The mean is 2 ms, a **1 ms reduction**.

### 3. Round robin

B arrives before A's first quantum expires. At time 3, B starts and A goes to the back. C joins behind A at time 4, so the queue at time 6 is **A, C, B** from front to back.

    0 — A — 3 — B — 6 — A — 9 — C — 10 — B — 11 — A — 12

C first runs at time 9. Its response time is **9 − 4 = 5 ms**. A, B and C finish at 12, 11 and 10. Each waits 5 ms, so the mean is **5 ms**. Notice that A's response time is zero despite its 5 ms wait.

### 4. Switch overhead

The six runs have five boundaries. The extra delay does not change the queue order here. B is ready before the first switch and C arrives during B's run. Add 5 × 0.5 to 12 ms of useful work for **14.5 ms**.

**Self-check:** Without overhead, every timeline must end at 7 + 4 + 1 = 12 because the CPU is never idle.

## Further practice

For past questions, expand **Operating Systems** in [GateSathi's topic-wise GATE CS archive](https://gatesathi.online/gate-pyq/branch/cs#topics). The worksheet is self-contained. I work on GateSathi.
