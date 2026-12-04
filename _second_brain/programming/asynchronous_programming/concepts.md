---
title: Async concepts
topic: Programming
subtopic: "Asynchronous programming (TODO: look into async vs sync)"
order: 23
---

A thread executes a single program ("flow") and if it stops to wait for some result (network request, timer, user input, etc), it's blocked and can't finish its execution.  
If the program has to run once, this is not a problem... But there are scenarios in which a program, or part, needs to run multiple times having a queue of work to do (web servers, cycles, etc.).  
To optimize, some languages allow for concurrency, allowing multiple flows of the same code to start.  
When a flow is stuck it releases execution and the next flow can start/continue.

It's important to understand that this is not Parallelism. Only one flow runs at the same time.

## Concepts

Task: code wrapped in what is required to keep execution state  
Event Loop: Manages tasks. Starts tasks, waits for execution releases, decides what task runs next  
Futures / Promises: Placeholder for result that blocked execution

## Implementation

### async / await

`async` creates coroutines that have a mechanism to release when blocked.  
This means, using an example, only HTTP requests that use a coroutine can release the execution.

Syntax over futures, so all of the above reads top to bottom.  
`async` marks code that produces a future instead of a value.  
`await` means "pause this task until this future is ready, let others run meanwhile".

```python
import asyncio

async def fetch(x):
    await asyncio.sleep(1)
    return x

async def load():
    a = await fetch(1)           # pause here, loop runs others
    b = await fetch(2)           # pause here
    return a + b                 # reads like normal sequential code

print(asyncio.run(load()))       # 3
```

### Async

The whole picture: non-blocking code, written so it reads top to bottom.  
It gives concurrency without a thread per waiting thing.  
It is concurrency, not parallelism: only one flow of code runs at any moment, tasks just take turns.

```python
import asyncio

async def fetch(name, secs):
    await asyncio.sleep(secs)
    print(name, "arrived")

async def main():
    await asyncio.gather(fetch("A", 2), fetch("B", 1))   # one thread, both waiting

asyncio.run(main())              # B arrived, A arrived
```

### Constraints

`await` by itself does nothing.  
`await` only works with coroutines that can release the execution.  

So for release to work, the library tools must also be async ready.

```python
import asyncio, time

async def quick():
    time.sleep(10)               # this sleep WILL block the execution
    return 1

async def main():
    await quick()                # finishes without suspending, so no release
    await asyncio.sleep(1)       # suspends: asyncio function know how to release
```

### Future

Placeholder for a result that doesn't exist yet.  
`await` on a pending future releases the execution until someone sets the result.  
Use case: start the work now, use the result later.

```python
import asyncio

async def fetch():
    await asyncio.sleep(1)
    return 42

async def main():
    t = asyncio.create_task(fetch())   # a future: the result comes later
    print("doing other work")           # runs right away
    print(await t)                      # releases here, resumes with 42

asyncio.run(main())
```

