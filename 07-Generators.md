A generator is a function that produces a sequence of values lazily, one at a time, instead of building the whole sequence in memory.

* It uses yield instead of return.
* Calling it returns a generator object, which you iterate over to get the values.


## 1. A Generator Function Returns a Generator Object
A regular function runs its body when called and returns a value. A generator function does not run its body when called. It returns a generator object instead.
```python
def gen_values():
    yield 1
    yield 2
    yield 3

gen_obj = gen_values()
print(gen_obj)  # <generator object gen_values at 0x00000221E8DF5BC0>
```
The hex number is a memory address and will differ on every run.

## 2. Getting Values with next()
The `next()` function asks the generator for its next value.

* The first call runs the function body until the first yield, returns that value, and pauses.
* Each later call resumes from where it paused, runs to the next yield, returns that value, and pauses again.
* Local variables and the current position are preserved between calls.

```python
gen_obj = gen_values()

print(next(gen_obj))  # 1  (runs to the first yield, then pauses)
print(next(gen_obj))  # 2  (resumes, runs to the second yield, then pauses)
print(next(gen_obj))  # 3  (resumes, runs to the third yield, then pauses)
```

## 3. Calling next() Beyond the Last Value
When the function finishes with no more yield statements, the next call raises a `StopIteration` exception. This signals that the generator is exhausted.

```python
gen_obj = gen_values()

next(gen_obj)  # 1
next(gen_obj)  # 2
next(gen_obj)  # 3
next(gen_obj)  # raises StopIteration
```

## 4. Iterating with a for Loop
A for loop calls next() automatically and handles StopIteration quietly, so the loop simply ends when the values run out.
```python
for i in gen_values():
    print(i)
# 1
# 2
# 3
```
A generator can only be used once. If you reuse an exhausted generator object, the loop produces nothing:
```python
gen_obj = gen_values()

for i in gen_obj:
    print(i)   # 1, 2, 3

for i in gen_obj:
    print(i)   # prints nothing: already exhausted
```



## Reference
https://www.youtube.com/watch?v=GWZf_B129zs&pp=ugUEEgJlbg%3D%3D