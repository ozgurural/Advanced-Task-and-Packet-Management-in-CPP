# Periodic tasks and packets in C++

**A small task manager in C++20: it runs your functions at fixed intervals and hands them the packets that came in for them.**

```mermaid
flowchart LR
    packets["Packets with a time stamp"] --> map["One map, sorted by time"]
    tasks["Tasks with an interval"] --> map
    map --> thread["Task thread, wakes once a second"]
    thread -- "interval is over" --> run["Your function, once per packet"]
```

A task and a packet belong together when they carry the same number: a task with the interval 5000 gets the packets stamped 5000, once every 5000 milliseconds.

## Build and run

You need CMake 3.22, a C++20 compiler with `std::jthread`, and [GoogleTest](https://github.com/google/googletest), which the build looks for.

```bash
cmake -B build
cmake --build build
./build/task_manager
```

The example adds two packets and three tasks, then waits. After five seconds the first two tasks run, each with both packets. Press Enter to stop.

```text
Adding packet 5000 seconds
Adding task 0 with interval 5000 seconds
Starting task manager
Executing tasks
FUNC-1- Packet data: 1 2 3 4
Executing tasks
FUNC-1- Packet data: 15 16 17 18
```

The bytes are printed in hexadecimal.

## Tests

```bash
./build/unit_tests
```

12 tests cover adding, removing and rescheduling tasks, the timing of a task, and the logger.

## Where to look

| Class | What it does |
| --- | --- |
| [`TaskManager`](src/TaskManager.cpp) | Holds the tasks and packets, and runs the threads |
| [`PeriodicTask`](src/PeriodicTask.cpp) | A function, its interval, and the last time it ran |
| [`PeriodicTaskFactory`](src/PeriodicTaskFactory.cpp) | Creates tasks |
| [`Packet`](include/Packet.h) | A time stamp and some bytes |
| [`Logger`](src/Logger.cpp) | Prints each line with a level and a timestamp |
