---
title: Async concepts
topic: Programming
subtopic: "Asynchronous programming (TODO: look into async vs sync)"
order: 23
---

Async exists to stop wasting the time a program spends waiting.

### Waiting

Most programs spend their time waiting, not computing: network, disk, timers.  
The CPU is idle while the answer is on its way.

```python
import time

start = time.time()
time.sleep(0.2)                  # stands in for a network call: CPU idle
print(time.time() - start)       # ~0.2s spent doing nothing
```

### Blocking

By default, the thread stops at the wait and does nothing else until it ends.

```python
import time

def fetch(name):
    time.sleep(1)                # blocks the whole thread
    return name

start = time.time()
fetch("A")
fetch("B")                       # can't start until A is done
print(time.time() - start)       # ~2s
```

### The problem

One stuck thread per wait doesn't scale.  
A server with many clients either needs a thread per client (memory, switching) or makes clients queue behind each other.

```python
import time

def serve(client):
    time.sleep(1)                # waiting on this client
    print("served", client)

for c in ["A", "B", "C"]:        # C waits 2s before it even starts
    serve(c)
```

### Non-blocking

The fix: don't sit at the wait.  
The thread starts the operation, moves on, and comes back when the result is ready.

```python
import socket

a, b = socket.socketpair()
a.setblocking(False)

try:
    a.recv(10)                   # nothing sent yet
except BlockingIOError:
    print("not ready, moving on")    # returns right away instead of waiting

b.send(b"hi")
print(a.recv(10))                # ready now: b'hi'
```

### Concurrency

The result of non-blocking: several things in progress at the same time, by interleaving. One worker is enough.

```python
import asyncio, time

async def fetch():
    await asyncio.sleep(1)

async def main():
    start = time.time()
    await asyncio.gather(fetch(), fetch())   # both wait at once, one thread
    print(time.time() - start)               # ~1s, not 2s

asyncio.run(main())
```

### Future

Coming back later needs a handle for a value that isn't there yet.  
Starting an async operation gives you one right away; the value is filled in later.  
It can be in two states: not ready (pending) or ready (holds the value).

```python
import asyncio

async def main():
    f = asyncio.get_running_loop().create_future()   # "a result, eventually"
    print(f.done())              # False: pending
    f.set_result(42)
    print(f.done(), f.result())  # True 42: ready

asyncio.run(main())
```

### Task

Something has to keep track of the futures in progress.  
A task is a unit of async work that the runtime keeps track of.  
Roughly: a future the runtime is driving to completion.

```python
import asyncio

async def work():
    await asyncio.sleep(1)
    return 42

async def main():
    t = asyncio.create_task(work())   # the loop starts driving it
    print(t.done())              # False
    print(await t)               # 42
    print(t.done())              # True

asyncio.run(main())
```

### Event loop

The runtime's loop that runs tasks.  
A task runs until it has to wait, then pauses; the loop runs another task.  
When the wait ends (response arrived, timer fired), the loop resumes the paused task.

```python
import asyncio

async def job(name):
    print(name, "start")
    await asyncio.sleep(0)       # pause: the loop runs the other task
    print(name, "end")

async def main():
    await asyncio.gather(job("A"), job("B"))

asyncio.run(main())              # A start, B start, A end, B end
```

### async / await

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

### Parallelism

Not the same as concurrency: several things running at the same instant. Needs several workers (cores).

```python
from multiprocessing import Pool

def square(n):
    return n * n

if __name__ == "__main__":
    with Pool(2) as p:           # 2 worker processes, can run on 2 cores
        print(p.map(square, [1, 2, 3, 4]))   # [1, 4, 9, 16]
```
