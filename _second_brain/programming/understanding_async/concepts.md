---
title: Async concepts
topic: Programming
subtopic: Understanding async (TODO: look into async vs sync)
order: 23
---

### Waiting

Most programs spend their time waiting, not computing: network, disk, timers.  
The CPU is idle while the answer is on its way.

```
send request ........ (waiting 200ms) ........ got response
              CPU idle during the dots
```

### Blocking

The thread stops at the wait and does nothing else until it ends.

```
thread: [send] ..waiting.. [use response]
                ^ thread stuck, can't run anything else
```

### Non-blocking

The thread doesn't stop at the wait: it starts the operation, moves on, and comes back when the result is ready.

```
thread: [send A] [send B] [do other work] [A ready: use A] [B ready: use B]
```

### Concurrency

Several things in progress at the same time, by interleaving. One worker is enough.

```
one thread:  A--  B--  A--  B--  A--
             (switch whenever one is waiting)
```

### Parallelism

Several things running at the same instant. Needs several workers (cores).

```
core 1:  A-----A-----A
core 2:  B-----B-----B
```

### Async

Non-blocking code, written so it reads top to bottom.  
It gives concurrency without a thread per waiting thing.

```
fetch A and fetch B both wait on the network:
one thread starts both, and handles each when its answer arrives
```

### Future

A placeholder for a value that isn't there yet.  
Starting an async operation gives you one right away; the value is filled in later.  
It can be in two states: not ready (pending) or ready (holds the value).

```
let f = fetch(url);     // f is not the response, it is "a response, eventually"
// pending ... pending ... ready(response)
```

### Task

A unit of async work that the runtime keeps track of.  
Roughly: a future the runtime is driving to completion.

### Event loop

The runtime's loop that runs tasks.  
A task runs until it has to wait, then pauses; the loop runs another task.  
When the wait ends (response arrived, timer fired), the loop resumes the paused task.

```
loop:
  run a task that is ready, until it must wait
  when a wait finishes, mark its task ready again
```

### async / await

Syntax over futures.  
`async` marks code that produces a future instead of a value.  
`await` means "pause this task until this future is ready, let others run meanwhile".

```
async fn load():
    a = await fetch(url_a)    // pause here, loop runs others
    b = await fetch(url_b)    // pause here
    return a + b              // reads like normal sequential code
```
