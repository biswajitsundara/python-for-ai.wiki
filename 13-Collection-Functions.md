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

