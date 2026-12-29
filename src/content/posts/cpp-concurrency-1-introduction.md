---
title: 'Introduction to C++ Concurrency'
published: 2026-12-26
draft: false
description: 'C++ Concurrency: Introducing some common ideas including atomics, mutexes, threads, and general issues related to concurrency.'
series: 'C++ Concurrency'
tags: ['cpp', 'concurrency', 'c++11']
---

# C++ Concurrency Series
:::important
The tutorial series will reference C++ Concurrency code located in this [repository](https://github.com/KielCruey/cpp-concurrency). Go into the directory with the same name as the article's title for all code in this article.
:::

## Introduction to Concurrency
In this article, we will be exploring mutexes, threads, and important topics related to C++ concurrency.
We will examine how c++11 mechanisms allow multiple tasks to be completed, and what appears to be simultaneously, but in really, just context switching between tasks through resource sharing.

Eventually, we will introduce some examples and then discover some concurrency issues.
Then we will look at how to solve some these problems through concurrency mechanisms and tools in the standard c++ library.

It's important to remark again, concurrency is about resource sharing and lifetime management.
If anything that's sinks in after reading this article, please remember this!

## Basic Concepts
Before getting into the code, let's define some basic concepts relating to concurrency.

### Processes vs. Threads
A <u>process</u> is an independent program with its own memory and resource space. 
Think of a process as an active instance of a program on the computer's memory, and it can almost be anything as long as it's executing instructions.
Operating systems are synonymous with creating and destroying processes, and in most cases, OSs control the creation and destruction of these processes.

On the other hand, a <u>thread</u> is independent sequency of execution within a process that shares the process's memory and resource space.
In C++, a thread can do one of two options, join or detach.
When a thread’s job is ready to start or is done and has nothing else to do, the verbiage used is, the thread is <u>joinable</u>. 
It's prepared or completed a task.
However, a <u>detached</u> thread means the thread is in the background until the lifetime of the thread's program.
With that being said, the thread is in free space and unable to be controlled by the programmer thereafter.

To summarize, a process is a unit of resources, while a thread is a unit of scheduling and execution.

### Concurrency vs. Parallelism
<u>Concurrency</u> is when two or more events occur while overlapping **lifetimes**. 
Multiple things can occur at once; however, the order matters, and some tasks have to wait on shared resources before execution. 
When dealing with concurrency, resource management (ownership, acquisition/releasing of memory) is paramount and c++ STL (standard template library) gives us management tools.

Concurrency can be thought of as more of a **software** problem. Without proper management via software, race conditions, improper read-modify-write, or -- the worst thing -- a deadlock can occur. It's the programmer's responsibility to prevent deadlocks in any program.

<u>Parallelism</u> occurs when executing multiple calculations, instructions, or tasks at the exact same moment using multiple processing units or cores.
Parallelism is related to processes managed by, usually, an operating system.
When a system is capable of parallelism, that means the system has multiple points to acquire its own resources.

Parallelism can be thought of as more of a **hardware** problem, and the true issue with parallelism is hardware bottlenecking.
Therefore, if you have multiple CPUs, MCUs, GPUs, or OSs, you have a capability/capacity of parallelism.

Although concurrency and parallelism are related, they are not the same thing. Understanding this distinction is important when designing multithreaded applications.

### Atomicity
Atomicity is when an operation behaves as a single, indivisible unit; either it completes it task entirely or it doesn’t happen at all, with no half-finished or intermediate states visible to anything else.
This concept is vital to concurrency, especially when data is shared.

To better comprehend atomicity, let's look at the figure below.
![Atomicity](../post-pictures/cpp-concurrency/Introduction/sequential-vs-atomic-execution.png 'Sequential vs. Atomicity') 

When steps are taken for a [read-modify-write](https://en.wikipedia.org/wiki/Read%E2%80%93modify%E2%80%93write) operation, which occurs often in concurrency, protection of partial states are necessary for the [critical sections](https://en.wikipedia.org/wiki/Critical_section) of code. 

In the sequential execution example (left side of the figure), the observer reads before the modify action, the observer will hold out-of-date data. 
The out-of-date data may affecting the decision or actions of the observer's tasks.
Ultimately, causing cascading effects throughout the software program.

However, by using the the std::atomic primitive, a read-modify-write task will be protect within all of the actions through an atomic execution (right side of the figure) by not allowing an external observer to view the data in an impartial state.

### Race Conditions
Another important concern in concurrency programming isn't just data, but the order of task execution. 
When tasks are reordered in an incorrect order, the program may experience unpredictable behavior or may cause a crash.
Always prevent such behaviors at all costs.

Understanding these race conditions results in safer and increased program stability.
Let's at a look.

There are a few situations -- but not exhaustive list -- when race conditions can occur in a program:
- when a observer accesses a partial state before another task writes to that state, causing out-of-date state
- logical order of the tasks differ than the system expects

When there's any concern of a race condition, then locking and unlocking mechanisms (like a mutex) are needed for protection.

With race conditions, we will see that when dealing with order, std::atomic doesn't solve every concurrency problem. 
Although atomic operations protect individual operations on shared data, they do not automatically protect larger sequences of operations.
Std::threads can expand their scope to larger critical sections -- not just data -- including multiple lines of code or even subroutines.
Mutexes allows us to protect larger scoped issues in which race conditions can appear.

## Standard Template Libraries (STL)
C++ gave us tools when dealing with concurrency.
Let's take look at some libraries in depth.

### \<Atomic> (c++11)
To reiterate, an atomic operation guarantees indivisible execution and inter-thread synchronization without the use of explicit locks.
Std::atomic provides a wrapper around a data type that allows specific operations to be performed safely across multiple threads without requiring a mutex.
In other words, atomic operation is an operation that is guaranteed to execute as a single transaction (CppCon -- Pikus, 2017).
Therefore, they satisfy atomicity property without allowing any observer to peek at partial states.

#### Atomic STL Examples
Here's some examples on how to use atomics, and they even work with your own defined classes as well.

```c++ title="libraries/atomic/main.cpp"
#include <atomic>

class MyClass
{
public:
    int value{};
};

int main() {
    std::atomic<int> a;
    std::atomic<double> b{};
    std::atomic<MyClass> mc{};

    return 0;
}
```

### \<Mutex> (c++11)
Mutex is a synchronization primitive that can be used
to protect shared data from being simultaneously accessed by multiple threads.

To understand mutexes, a section of code (via thread
or process) contains critical section via shared resource, a lock must protect those tasks.
Unlike atomics that only protect data, mutexes can help protect larger scope of code and ensure that operations involving shared resources execute in a controlled manner.
We will see that later in the series, however, that mutexes have a larger scope than atomics to help concurrency issues.

#### Mutex STL Examples
In this example code, we have two counters, two mutexes, and two threads.
The lock(), unlock(), and try_lock() functions are showcased and shown how to use them properly.

The following functions are available via std::mutex class:
- <u>lock</u>: just like locking a door, if you only have the key to that room, then nobody else can access it.
That's exact what a lock does.
Except, in this example, it allows data to change the program's critical section without other observers entering the room.
- <u>unlock</u>: just like unlocking a door, anybody has ability to enter/exit and use any resources inside the room. 
But in terms of C++ mutexes, unlocking is a terminology equivalent to releasing resources back to the program.
- <u>try_lock</u>: this function outputs a boolean, and checks if the mutex is already locked by another mutex. 
Remember, calling lock twice before unlocking, puts the program in an undefined state or a deadlock.
However if try_lock is "True", then the mutex <u>automatically</u> gets locked.

```c++ title="libraries/mutex/main.cpp"
#include <mutex>
#include <thread>
#include <iostream>

// mutex functions: lock, try_lock, lock

int exclusiveCounter{};
int sharedCounter{};

std::mutex em{}; // exclusive mutex
std::mutex sm{}; // shared mutex

void sharedCount() {
    for (int i = 0; i < 100; i++) {
        sm.lock();
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
        sharedCounter++;
        sm.unlock();

        std::cout << "sharedCounter:" << sharedCounter << "\n";
    }
}

void exclusiveCount() {
    // if try_lock succeeds, then the mutex automatically locks
    while (true) {
        if (sm.try_lock()) {
            sharedCounter++;
            sm.unlock();
        }
        else{
            em.lock();
            std::this_thread::sleep_for(std::chrono::milliseconds(1));
            exclusiveCounter++;
            em.unlock();

            std::cout << "exclusiveCounter:" << exclusiveCounter << "\n";
        }
    }
}

int main() {
    std::thread et(exclusiveCount);
    std::thread st(sharedCount);

    et.detach(); // works in the background -- lifetime of the program
    st.join();

    return 0;
}
```

### \<Thread> (c++11)
In computer science, a thread is a lightweight sub-task or flow of control that lives inside a process. 
Or, a thread of execution is the smallest sequence of programmed instructions that
can be managed independently by a scheduler, which is typically a part of the operating system (Wikipedia contributors -- Thread, 2026). 

A thread must be **joinable** or **detached** before its  thread object is destroyed.
By stating a thread is joinable means it's prepared to run or finished its task and, sometimes, it produced an output.
However, if a thread is detached, that means the program can't access the thread anymore. 
Ultimately, it's out of scope, however it's running in the **background** until the lifetime of the application you're running.

#### Thread STL Example
The following functions are available via std::thread class:
- <u>get_id</u> -- returns the thread's identification number.
- <u>hardware_concurrency</u> -- returns a hinted number of concurrent hardware threads. This functions isn't well defined in the STL.
- <u>native_handle</u> -- returns the operating system's address for the current thread.
- <u>joinable</u> -- checks if the current thread is joinable.

```c++ title="libraries/threads/main.cpp"
#include <mutex>
#include <thread>
#include <iostream>

// get_id, hardware_concurrency, native_handle, joinable

int counter{};

void count() {
    for (int i = 0; i < 1'000'000; i++) {
        counter++;
    }
}

int main() {
    std::thread t(count);

    std::thread::id id = t.get_id(); // thread's identification
    int hw = std::thread::hardware_concurrency(); // the maximum number of threads on your OS
    auto nh = t.native_handle(); // the operating system's address for the given thread

    std::cout << "is thread joinable? " << t.joinable() << "\n"; // 1 is false
    t.join();
    std::cout << "is thread joinable? " << t.joinable() << "\n"; // 0 is true

    std::cout << "counter: " << counter << "\n";
    std::cout << "id: " << id << "\n";
    std::cout << "hw threads: " << hw << "\n";
    std::cout << "native handle:" << nh << "\n";

    return 0;
}
```

#### Threads Must Join or Detach Example
In this example, the background thread is detached and the count thread is joinable.
Once the count thread finishes it task, the program stops and eventually stops the background thread.

```c++ title="thread-must-join-or-detach\main.cpp"
#include <thread>
#include <iostream>
#include <chrono>

// when you detach a thread, you can never reference it again
int counter{};

static void backgroundTask() {
    using namespace std::chrono_literals;

    while (true) {
        std::cout << "background task incomplete\n";
        std::this_thread::sleep_for(1s); // sleeps for 1 second
    }
}

static void count() {
    using namespace std::chrono_literals;
    for (int i = 0; i <= 10; i++) {
        std::cout << i << "\n";
        std::this_thread::sleep_for(0.5s);
    }
}

int main() {
    std::thread t1(backgroundTask); 
    std::thread t2(count);

    t1.detach(); // detached thread will last until the lifetime of the program
    t2.join(); // joined thread will complete its task and terminate

	return 0;
}
```

## Problems with Concurrency
When dealing with concurrency in C++, the main issues include:
- incorrect calculation results (lack of critical section protection)
- deadlock (improper lock\unlock issues)

For the following programs, we will show the issues in code, and how to solve them via concurrency tools and mechanisms.

### Problem #1 -- Incorrect Calculation Values
In this example, the counters should increment to 2 million.
However, because of the lack of critical section protection, the value will won't necessarily be the predicted 2 million.

```c++ title="problems-with-concurrency/problems/critical-section/main.cpp"
#include <thread>
#include <iostream>

// program should increment counter to 2 million, however it doesn't.
// proper concurrency mechanisms aren't used which causes this issue
int counter{};

void count() {
    for (int i = 0; i < 1'000'000; i++) {
        counter++;
    }
}

int main() {
    // we are calling the global counter to count to 1 million twice
    std::thread t1{count};
    std::thread t2{count};

    t1.join();
    t2.join();

    std::cout << counter;

    return 0;
}
```

After running the code three times, the answer is different every time. 
It doesn't matter that the wrong values aren't the same.
The point is the incorrect value can vary because the number of conflicting unprotected operations is unpredictable.

![Problems with Concurrency](../post-pictures/cpp-concurrency/Introduction/problems-with-concurrency-1.png 'First Run -- Output 1') 

![Problems with Concurrency](../post-pictures/cpp-concurrency/Introduction/problems-with-concurrency-2.png 'Second Run -- Output 2') 

![Problems with Concurrency](../post-pictures/cpp-concurrency/Introduction/problems-with-concurrency-3.png 'Third Run -- Output 3') 

## Proposed Solutions
To solve this problem, we have three potential solutions:
- using atomics (solution #1)
- using mutex (solution #2)
- using mutex with lock guards (solution #3)

### Solution #1 -- Atomics
In this example, the counter primitive is protected by the atomic library. 
This is the simplest solution by only protecting the critical section of the read-modify-write (RMW) operation through atomicity.

```c++ title="problems-with-concurrency/solutions/critial-section/solved-atomics/main.cpp"
#include <atomic>
#include <thread>
#include <iostream>

// using std::atomic lib, solves the critical section of read-modify-write (RMW) issue

std::atomic<int> counter{};

void count() {
    for (int i = 0; i < 1'000'000; i++) {
        counter += 1;
    }
}

int main() {
    std::thread t1{count};
    std::thread t2{count};

    t1.join();
    t2.join();

    std::cout << counter;

	return 0;
}
```

![Problems with Concurrency](../post-pictures/cpp-concurrency/Introduction/solution.png 'Correct Solution') 

### Solution #2 -- Mutex
In this example, the "counter" primitive is protected by a mutex.
The locking and unlocking of a mutex can protect a bigger scope of code.
Using a mutex is quite of an overkill in this example, however, it illustrates direct usage how mutexes manages the critical section of code similar to an std::atomic.

```c++ title="problems-with-concurrency/solutions/critical-section/solved-mutex/main.cpp"
#include <thread>
#include <mutex>
#include <iostream>

// mutexes help preserve the critical section of read-modify-write (RMW) as well

std::mutex m;
int counter{};

void count() {
    for (int i = 0; i < 1'000'000; i++) {
        m.lock();
        counter += 1;
        m.unlock();
    }
}

int main() {
    std::thread t1{count};
    std::thread t2{count};

    t1.join();
    t2.join();

    std::cout << counter;

	return 0;
}
```

![Problems with Concurrency](../post-pictures/cpp-concurrency/Introduction/solution.png 'Correct Solution') 

### Solution #3 -- Mutex with Lock Guard
In this example, instead of manually calling mutex's unlock/lock functions, we will use another tool called a lock guard.
A lock guard uses [resource acquisition is initialization](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization) (RAII) c++ idiom to manage the locking an unlocking automatically.
Fundamentally, lock guards support safer concurrency mechanism (via automatic locking and unlocking) and prevents deadlocking.

```c++ title="problems-with-concurrency/solutions/critical-section/solved-lock-guard/main.cpp"
#include <thread>
#include <mutex>
#include <iostream>

std::mutex m;
int counter{};

void count() {
    for (int i = 0; i < 1'000'000; i++) {
        std::lock_guard<std::mutex> lg(m);
        counter += 1;
    }
}

int main() {
    std::thread t1{count};
    std::thread t2{count};

    t1.join();
    t2.join();

    std::cout << counter;

	return 0;
}
```

![Problems with Concurrency](../post-pictures/cpp-concurrency/Introduction/solution.png 'Correct Solution') 

## Problem #2 -- Deadlock
In this example, two threads attempt to acquire two mutexes in different order.
As the programs starts both threads, the operating system will context switch between the threads in a concurrency fashion.

However, there's a case in which the mutexes are both locked at the same time, causing the mutexes to wait on each other but this never happens.
This is a deadlock.

```c++ title="problems-with-concurrency/problems/deadlock/main.cpp"
#include <iostream>
#include <mutex>
#include <thread>
#include <chrono>

std::mutex m1;
std::mutex m2;
int value1{};
int value2{};

void incrementValue1(int num) {
    for (int i = 0; i < num; i++) {
        m1.lock();
        // incrementValue1 function locks mutex1 (m1) then 
        // incrementValue2 function locks mutex2 (m2)
        // m1 and m2 are waiting for each other to finish,
        // and no unlocking function is next in line for both functions
        std::this_thread::sleep_for(std::chrono::seconds(1)); 
        m2.lock();
        value1++;
        m2.unlock();
        m1.unlock();
    }
}

void incrementValue2(int num) {
    for (int i = 0; i < num; i++) {
        m2.lock();
        m1.lock();
        value2++;
        m1.unlock();
        m2.unlock();
    }
}

int main() {
    std::thread t1(incrementValue1, 1'000'000);
    std::thread t2(incrementValue2, 1'000'000);

    t1.join();
    t2.join();

    // program never executes these lines
    std::cout << value1 << std::endl;
    std::cout << value2 << std::endl;

    return 0;
}
```

If you run the program, there won't be any output. 
The program waits until it can proceed to the next execution, but a deadlock occurs, and the program stalls forever.

### Solution #1 -- Threads with Independent Mutexes
Mutexes can be a great mechanism to help with concurrency, however misusing them can cause deadlocks as shown in the problem #2.
Using too many mutexes can cause a latching gateway, and conclude to an inevitable deadlock.

```c++ title="problems-with-concurrency/solutions/deadlock/solved-deadlock/main.cpp"
#include <mutex>
#include <thread>
#include <chrono>
#include <iostream>

std::mutex m1;
std::mutex m2;
int value1{};
int value2{};

void incrementValue1(int num) {
    for (int i = 0; i < num; i++) {
        m1.lock();
        std::this_thread::sleep_for(std::chrono::nanoseconds(100));
        value1++;
        m1.unlock();
    }
}

void incrementValue2(int num) {
    for (int i = 0; i < num; i++) {
        m2.lock();
        value2++;
        m2.unlock();
    }
}

int main() {
    std::thread t1(incrementValue1, 1'000);
    std::thread t2(incrementValue2, 1'000);

    t1.join();
    t2.join();
    
    std::cout << value1 << std::endl;
    std::cout << value2 << std::endl;

    return 0;
}
```

As we see, the program counts to the expected value of ten; however, if you run it multiple times, we can see there's some slight difference is the output especially the order.

The operating system schedules threads independently of one another.
The scheduler's execution order can occur whenever the OS has resource power causing the intermittent order. 
The operating system will complete the tasks, however there's some leniency and liberties it will take while doing so.   

![Problems with Concurrency](../post-pictures/cpp-concurrency/Introduction/join-or-detach-threads-1.png 'Correct Solution -- First Run') 

![Problems with Concurrency](../post-pictures/cpp-concurrency/Introduction/join-or-detach-threads-2.png 'Correct Solution -- Second Run') 

## Conclusion
In this article, we introduced some basic concepts (processes, threads, concurrency, parallelism, atomicity, race conditions) of concurrency, and why they are important.

Additionally, we looked at concurrency libraries (mutex, thread, atomic) and give some practical example how to use them.

Finally, we described how some common concurrency issues (deadlock, read-modify-write), and several ways how to prevent and solve them.

## Resources
CppCon. (2017, October 10). CppCon 2017: Fedor Pikus “C++ atomics, from basic to advanced. What do they really do?” [Video]. YouTube. https://www.youtube.com/watch?v=ZQFzMfHIxng

Wikipedia contributors. (2026, December 11).
Thread (computing). Wikipedia. https://en.
wikipedia.org/wiki/Thread_%28computing%29