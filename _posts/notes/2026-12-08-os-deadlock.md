---
title: "Deadlock and Starvation in Operating Systems"
categories:
  - Learning Notes
  - Operating System
tags: [os, concurrency, deadlock, starvation, synchronization, scheduling, mutex]
---

# Deadlock and Starvation

Operating systems manage multiple processes and threads that execute concurrently and compete for shared resources.

When multiple execution contexts need the same resources, synchronization and resource allocation become important.

Two problems that can arise are **deadlock** and **starvation**.

Both can prevent a thread from making progress, but they have different causes and characteristics.

## 1. Deadlock

A deadlock occurs when a group of processes or threads becomes permanently blocked because each is waiting for a resource or event that can only be provided by another member of the same group.

In other words, the threads are waiting for one another, and none of them can make progress.

### Example

Consider two threads and two mutexes:

- Thread A owns Mutex 1 and wants Mutex 2.
- Thread B owns Mutex 2 and wants Mutex 1.

Neither thread can continue because each is waiting for a mutex held by the other.

```text
       Thread A
           |
           | Holds Mutex 1
           |
           v
      Requests Mutex 2
           |
           | Waiting
           v
      Mutex 2
           |
           | Held by
           v
       Thread B
           |
           | Holds Mutex 2
           |
           v
      Requests Mutex 1
           |
           | Waiting
           v
      Mutex 1
           |
           | Held by
           v
       Thread A
```

The system has reached a deadlock.

### Four Necessary Conditions for Deadlock

According to the Coffman conditions, a deadlock can occur only when all four of the following conditions hold simultaneously.

#### 1. Mutual Exclusion

At least one resource must be non-shareable.

Only one thread can use that resource at a time.

For example, a mutex allows only one thread to hold the lock at a time.

#### 2. Hold and Wait

A thread holds one or more resources while waiting to acquire additional resources.

For example:

- Thread A holds Mutex 1.
- Thread A requests Mutex 2.
- Mutex 2 is currently unavailable.

#### 3. No Preemption

Resources cannot be forcibly taken away from a thread. They must be released voluntarily.

For example, a thread holding a mutex must release it before another thread can acquire it.

#### 4. Circular Wait

A circular chain of threads exists where each thread waits for a resource held by the next thread in the chain.

For example:

```text
Thread A waits for Thread B
Thread B waits for Thread C
Thread C waits for Thread A
```

This creates a circular dependency.

**Important:** All four conditions must hold for a deadlock to occur. Preventing at least one of them is sufficient to prevent deadlock under the classical resource-allocation model.

## 2. Deadlock Handling Strategies

Operating systems and concurrent applications use several strategies to deal with deadlocks.

### 2.1 Deadlock Prevention

Deadlock prevention ensures that at least one of the four necessary conditions can never hold.

Examples:

**Prevent circular wait:**

Establish a global ordering for acquiring locks.

For example, assign an order:

```text
Mutex 1 < Mutex 2 < Mutex 3
```

Every thread must acquire locks in ascending order.

This prevents circular dependencies.

**Prevent hold and wait:**

Require a thread to acquire all required resources before beginning execution.

This can reduce resource utilization and introduce other problems, but it prevents the hold-and-wait condition.

### 2.2 Deadlock Avoidance

Deadlock avoidance evaluates resource allocation requests before granting them.

The system grants a request only if doing so keeps the system in a safe state.

A safe state is one in which there exists an ordering of processes that allows all of them to complete.

A classic deadlock avoidance algorithm is the **Banker's Algorithm**.

It requires information about the maximum resource requirements of processes.

### 2.3 Deadlock Detection and Recovery

Instead of preventing deadlocks, a system may allow them to occur, detect them, and recover.

Detection techniques include:

- Wait-for graphs.
- Resource-allocation graphs.
- Periodic deadlock detection algorithms.

Recovery techniques include:

- Terminating one or more processes.
- Preempting resources where possible.
- Rolling back processes to a previous safe state.

In practice, many general-purpose operating systems do not perform universal deadlock detection for arbitrary application mutexes. Application developers are responsible for avoiding many such deadlocks.

## 3. Starvation

Starvation occurs when a thread or process is continuously denied access to the resources or CPU time it needs, preventing it from making progress.

Unlike deadlock, other threads may continue executing normally.

The problem is that a particular thread is repeatedly overlooked or disadvantaged.

### Example: CPU Scheduling

Consider three processes:

- Process A: High priority.
- Process B: High priority.
- Process C: Low priority.

Suppose the scheduler always selects the highest-priority runnable process.

If high-priority processes continuously arrive, Process C may never receive CPU time.

Even though the system is making progress, Process C is starving.

### Example: Lock Acquisition

Consider a mutex shared by several threads.

A thread repeatedly attempts to acquire the mutex, but other threads continuously acquire it first.

If the locking mechanism does not guarantee fairness, the waiting thread may be postponed indefinitely.

This is another example of starvation.

## 4. Causes of Starvation

Common causes include:

### Priority Scheduling

Low-priority processes may never execute if higher-priority processes continuously consume CPU time.

### Unfair Locking

A synchronization primitive may not guarantee that waiting threads acquire a lock in the order they requested it.

### Resource Allocation Policies

A resource allocation algorithm may repeatedly favor certain processes over others.

### Reader-Writer Synchronization

In a reader-preference reader-writer lock, new readers may continuously acquire read access while a writer waits.

If readers keep arriving, the writer may starve.

## 5. Starvation Prevention

Several techniques can reduce or eliminate starvation.

### 5.1 Aging

Aging gradually increases the priority of a process or thread based on how long it has waited.

For example:

```text
Initial priority:  Low
Waiting time:      Increases
Priority:          Gradually increases
Eventually:        Gets CPU time
```

This helps prevent low-priority processes from being ignored indefinitely.

### 5.2 Fair Scheduling

A fair scheduler attempts to distribute CPU time among runnable tasks according to a defined fairness policy.

Linux's Completely Fair Scheduler (CFS), historically, used virtual runtime to track CPU usage and make scheduling decisions.

Modern Linux uses the EEVDF scheduling approach, which considers eligibility and virtual deadlines when selecting tasks.

### 5.3 Fair Locks

A fair synchronization mechanism attempts to grant access to waiting threads according to a defined ordering, often FIFO.

This prevents a thread from being repeatedly bypassed by newly arriving threads.

However, fairness can introduce performance overhead and does not necessarily guarantee progress if the lock holder itself cannot run.

## 6. Deadlock vs. Starvation

Although both problems can prevent progress, their characteristics are different.

| Property | Deadlock | Starvation |
|---|---|---|
| Main cause | Circular dependency or resource waiting | Unfair resource allocation |
| Progress | Deadlocked participants cannot progress | Other threads may continue |
| Resource ownership | Often involves resources held by waiting threads | Not necessarily |
| Circular wait | Required in the classical model | Not required |
| System activity | Deadlocked group makes no progress | System may remain productive |
| Typical solution | Prevention, avoidance, detection and recovery | Fairness, aging, fair scheduling |

### Can Deadlock and Starvation Occur Together?

Yes.

A system can contain a group of deadlocked threads while another thread experiences starvation because of an unfair scheduling or resource allocation policy.

They are different concurrency problems and should be analyzed separately.

## 7. Livelock

Livelock is another concurrency problem related to deadlock.

In a livelock, threads are not blocked. They continue executing and reacting to one another, but they fail to make useful progress.

### Example

Imagine two threads that detect a conflict and repeatedly release their locks to let the other thread proceed.

Both threads continuously retry, detect the same conflict, and back off again.

They remain active, but neither completes its operation.

```text
Thread A: Acquire -> Conflict -> Release -> Retry
Thread B: Acquire -> Conflict -> Release -> Retry

             Repeated indefinitely
```

### Deadlock vs. Livelock vs. Starvation

| Problem | Thread behavior | System progress |
|---|---|---|
| Deadlock | Blocked waiting | Deadlocked threads make no progress |
| Livelock | Active, repeatedly retrying | No useful progress by participants |
| Starvation | Waiting or repeatedly losing access | Other threads can make progress |

## 8. Practical Example in Go

Consider two goroutines acquiring two mutexes in opposite orders.

```go
var mutexA sync.Mutex
var mutexB sync.Mutex

func workerA() {
    mutexA.Lock()
    mutexB.Lock()

    // Critical section

    mutexB.Unlock()
    mutexA.Unlock()
}

func workerB() {
    mutexB.Lock()
    mutexA.Lock()

    // Critical section

    mutexA.Unlock()
    mutexB.Unlock()
}
```

If `workerA` acquires `mutexA` while `workerB` acquires `mutexB`, both can become blocked waiting for the other mutex.

This is a potential deadlock.

### Fix: Consistent Lock Ordering

Both workers should acquire locks in the same order:

```go
func workerA() {
    mutexA.Lock()
    mutexB.Lock()

    // Critical section

    mutexB.Unlock()
    mutexA.Unlock()
}

func workerB() {
    mutexA.Lock()
    mutexB.Lock()

    // Critical section

    mutexB.Unlock()
    mutexA.Unlock()
}
```

Now circular wait is prevented because both workers follow the same lock ordering.

## 9. Key Takeaways

- Deadlock occurs when threads wait on one another in a circular dependency and cannot progress.
- Deadlock requires four conditions: mutual exclusion, hold and wait, no preemption, and circular wait.
- Deadlock can be prevented by breaking at least one necessary condition.
- Deadlock avoidance uses resource-allocation decisions to maintain a safe state.
- Starvation occurs when a thread is repeatedly denied the resources it needs.
- Starvation can happen even when the system continues making progress.
- Aging and fair scheduling help prevent starvation.
- Livelock occurs when threads remain active but cannot make useful progress.
