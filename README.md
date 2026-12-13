# CPU Scheduling Simulators (Operating Systems)

Two C++ console programs that simulate CPU scheduling algorithms, written for an Operating Systems course at Multimedia University.

| File | Algorithm |
|---|---|
| `fcfsFinal.cpp` | Preemptive priority scheduling, with ties broken first come, first served |
| `srtnFinal.cpp` | Shortest Remaining Time Next (SRTN), with priority |

Each program reads process arrival times, burst times and priorities, then prints the processes sorted by arrival and the execution timeline as a text Gantt chart (for example `0-P1-3-P2-7`).

## Build and run

```bash
g++ fcfsFinal.cpp -o fcfs && ./fcfs
g++ srtnFinal.cpp -o srtn && ./srtn
```
