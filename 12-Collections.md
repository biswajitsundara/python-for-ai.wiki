Collection of items in python are called as `container data type` or `built-in collection`

## Quick Overview
Type | Syntax | Ordered | Mutable | Duplicates | Typical use
-- | -- | -- | -- | -- | --
list | [1, 2, 3] | Yes | Yes | Yes | General-purpose sequence
tuple | (1, 2, 3) | Yes | No | Yes | Fixed group of values
set | {1, 2, 3} | No | Yes | No | Unique items, fast membership tests
dict | {"a": 1} | Yes (insertion order) | Yes | Unique keys | Key-value lookup

## 1. List
An ordered, mutable sequence. It can hold mixed types.

```python
fruits = ["apple", "banana", "cherry"]

fruits.append("date")        # add to end
fruits.insert(1, "blueberry")  # insert at index
fruits.remove("banana")      # remove by value
last = fruits.pop()          # remove and return last item

print(fruits[0])             # apple
print(fruits[-1])            # last item
print(fruits[1:3])           # slicing
print(len(fruits))
```

## 2. Tuple
Like a list, but immutable: it can’t be changed after creation.
```python
point = (3, 4)
x, y = point            # unpacking
print(point[0])         # 3

single = (5,)           # note the trailing comma for one item
# point[0] = 10         # TypeError
```

## 3. Set
An unordered collection of unique items.
* Membership checks (x in my_set) are very fast. 
* Note that {} creates an empty dict, not a set; use set() for an empty set. 
* Set items must be hashable, so you can’t put lists inside a set.
```python
nums = {1, 2, 2, 3, 3}
print(nums)             # {1, 2, 3}

nums.add(4)
nums.discard(10)        # no error if missing

a = {1, 2, 3}
b = {3, 4, 5}
print(a | b)   # union:        {1, 2, 3, 4, 5}
print(a & b)   # intersection: {3}
print(a - b)   # difference:   {1, 2}
```

## 4. Dictionary
Stores key-value pairs. Keys must be unique and hashable.
```python
person = {"name": "Ada", "age": 36}

print(person["name"])            # Ada
print(person.get("email", "N/A"))  # safe lookup with default

person["email"] = "ada@example.com"   # add/update
del person["age"]

for key, value in person.items():
    print(key, value)
```

## 5. The array Module
Python has no built-in `“array”` like C or Java. Lists fill that role. 
- The array module provides a more compact, type-restricted array:
```python
from array import array

nums = array("i", [1, 2, 3])   # "i" = signed int
nums.append(4)
print(nums)          # array('i', [1, 2, 3, 4])
# nums.append(2.5)   # TypeError: only ints allowed
```
- It saves memory when storing large numbers of primitive values
- but for numerical work, NumPy arrays (numpy.array) are the standard choice.

## 6. The collections Module
```python
from collections import Counter, defaultdict, deque, namedtuple

# Counter: count occurrences
print(Counter("banana"))   # Counter({'a': 3, 'n': 2, 'b': 1})

# defaultdict: auto-creates missing keys
groups = defaultdict(list)
groups["fruits"].append("apple")

# deque: fast appends/pops from both ends
q = deque([1, 2, 3])
q.appendleft(0)
q.pop()

# namedtuple: tuple with named fields
Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
print(p.x, p.y)
```