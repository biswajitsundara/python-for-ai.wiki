### 1. Dynamic Typing
* You do not need to declare a variable's data type before using it. 
* Python infers the type automatically when you assign a value.
```python
age = 25              #Integer
name = "Alia"         #String
print(name, age)
```

### 2. Case Sensitivity 
* Variable names are case-sensitive 
* `age`, `Age`, and `AGE` are three different variables.

### 3. Naming Convention
* Names must start with a letter or underscore (_)
* contain only alphanumeric characters and underscores
* `user_name` this is the most preferred format
```python
//Correct naming conventions
user_name = "Alia"
username = "Ranbir"
age2 = 26
_private = "This is a private variable"
```

```python
// Incorrect variable names (throws error)
1name = "Alia"             # Cannot start with a number  
user-name = "Alia"         # Cannot contain hyphens
user name = "Alia"         # Cannot contain spaces  
print(1name,user-name, user name)
``` 

### 4. References, Not Containers
* Variables act more like labels (references) pointing to objects in memory
* rather than containers holding data.