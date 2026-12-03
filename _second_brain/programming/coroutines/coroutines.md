---
title: Coroutines
topic: Programming
subtopic: Coroutines
order: 24
---

Coroutines are computer program components that can be suspended and resumed.  
They have been described as "functions whose execution you can pause".

Python implements this concepts in a few forms:

```python
def counter():                 # you create a coroutine by adding yields to functions
    yield 1                    # pause, hand back 1
    print("second round")      # resume here later
    yield 2

c = counter()                  # c is a coroutine, not the result
print(c)                       # <generator object counter ...>
print(next(c))                 # 1
print(next(c))                 # 2
```

Other examples of coroutines are async functions.

```python
import asyncio

async def one():
    await asyncio.sleep(0)     # pause here, resume later
    return 1

c = one()                      # c is a coroutine, not the result
print(c)                       # <coroutine object one ...>
print(asyncio.run(c))          # 1
```
