# Round-robin scheduler

A C program that simulates round-robin CPU scheduling. Enter each process's arrival time and running time, then a time quantum. It prints the turnaround and waiting time of each process in the order they finish.

I wrote it in January 2022 as coursework at Institut Teknologi Bandung. It follows a tutorial by M. Naik (Edureka), cited in [`REFERENCE.txt`](REFERENCE.txt).

## Build and run

```bash
gcc ROUND-ROBIN/main.c -o roundrobin
./roundrobin
```

Example with a quantum of 2:

| Process | Arrival | Time needed | Turnaround | Waiting |
|---|---|---|---|---|
| 1 | 0 | 5 | 12 | 7 |
| 2 | 1 | 3 | 8 | 5 |
| 3 | 2 | 8 | 14 | 6 |

It handles up to 10 processes.
