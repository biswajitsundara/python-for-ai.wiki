## 1. Map
The map() function applies a specified function to every item in an iterable (like a list, tuple, or string) and returns a lazy iterator (a map object) containing the transformed results
* Syntax `map(function, iterable, ...)`
```python
def double(x):
    return x * 2

numbers = [1, 2, 3, 4]
result = map(double, numbers)

print(list(result))  # Output: [2, 4, 6, 8]
```
#### Map with Lambda
```python
numbers = [1, 2, 3, 4]
squared = map(lambda x: x**2, numbers)

print(list(squared))  # Output: [1, 4, 9, 16]
```

#### Using Multiple Iterables
```python
list1 = [1, 2, 3]
list2 = [10, 20, 30]

# Adds corresponding elements from both lists
added = map(lambda x, y: x + y, list1, list2)

print(list(added))  # Output: [11, 22, 33]
```

## 2. Filter
The filter() function in Python is a built-in function used to extract elements from an iterable (like a list, tuple, or set) that satisfy a specific condition.
```python
# A function that checks for even numbers
def is_even(num):
    return num % 2 == 0

numbers = [1, 2, 3, 4, 5, 6]

# Convert the iterator back to a list to see the final output
even_numbers = list(filter(is_even, numbers))

print(even_numbers) 
# Output: [2, 4, 6]
```

## 3. Comprehension
List comprehension offers a shorter syntax when you want to create a new list based on the values of an existing list.
E.g : Based on a list of fruits, you want a new list, containing only the fruits with the letter "a" in the name.
```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

newlist = [x for x in fruits if "a" in x]

print(newlist)
```
Some other examples
```python
# condition
newlist = [x for x in fruits if x != "apple"]

# iteratables (this will print 1 to 9)
newlist = [x for x in range(10)]

# Transform the values in the list (['APPLE', 'BANANA', 'CHERRY', 'KIWI', 'MANGO'])
newlist = [x.upper() for x in fruits]
```

## 4. Sorted
The `sorted()` function returns a sorted list of the specified iterable object.
* You can specify ascending or descending order. 
* Strings are sorted alphabetically, and numbers are sorted numerically.
```python
a = (1, 11, 2)
x = sorted(a)
print(x)
```
Some more examples
```python
# The output [False, True, 1]
print(sorted([True, False, 1])) 

# This will arrange in descending order
a = ("h", "b", "a", "c", "f", "d", "e", "g")
print(sorted(a, reverse=True))

# Sort using the key parameter, this will print ['Jane', 'Sally', 'Jenifer']
a = ("Jenifer", "Sally", "Jane")
x = sorted(a, key=len)
print(x)


# Sort using function as the key
# Here it will multiply the numbers by 2 and then do the sorting
def myfunc(n):
  return n*2

a = (5, 3, 1, 11, 2, 12, 17)
x = sorted(a, key=myfunc)
print(x)
```
## 5. Enumerate
* The `enumerate()` function in Python is a built-in tool that allows you to loop through an iterable (like a list, tuple, or string) while automatically keeping track of the index (position) of each item.
* Instead of manually creating and incrementing a counter variable inside your loop, enumerate() gives you a counter out-of-the-box. 
* It packages the current index and the current item together into a tuple (index, item) on every iteration
```python
fruits = ['apple', 'banana', 'cherry']

for index, fruit in enumerate(fruits):
    print(f"Index {index}: {fruit}")
```
## 6. Zip
* The zip() function in Python is a built-in utility used to combine elements from multiple iterables (like lists, tuples, or strings) into a single iterator of tuples. 
* It pairs elements based on their positional index—the first items are grouped together, the second items together, and so on
```python
names = ["Alice", "Bob", "Charlie"]
scores = [85, 92, 78]

# Combine lists
zipped = zip(names, scores)

print(list(zipped))
# Output: [('Alice', 85), ('Bob', 92), ('Charlie', 78)]
```
We can unzip the data by combining zip() with the * unpack operator
```python
pairs = [('Alice', 85), ('Bob', 92), ('Charlie', 78)]

# Unzip into two separate tuples
names, scores = zip(*pairs)

print(names)   # Output: ('Alice', 'Bob', 'Charlie')
print(scores)  # Output: (85, 92, 78)
```
## 7. Any
The any() function in Python returns True if at least one element in an iterable is truthy. If the iterable is empty or all elements are falsy, it returns False
```python
nums = [2, 4, 6, 7]
print(any(x > 6 for x in nums))       # True  (at least one matches)

# Contains a mix of true and false values
print(any([False, 0, "Hello", None]))  # Returns True ("Hello" is truthy)

# All values are falsy
print(any([False, 0, "", None]))        # Returns False
```

## 8. All
* The `all()` function in Python is a built-in function that returns True if all elements in an iterable are truthy (or if the iterable is empty). If even one element evaluates to False (falsy), it immediately returns False
```python
numbers = [10, 20, 30, 40]

# Check if every number is greater than 5
result = all(x > 5 for x in numbers)
print(result)  # Output: True
```