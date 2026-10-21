Encapsulation means controlling how an object’s internal state is accessed and modified. 
- Python has no true private members, so it relies on naming conventions for signaling intent and properties for enforcing control.


## 1. Naming Conventions
- Python has no true private members. 
- Instead, it uses naming conventions to signal intent, 
- plus one mechanism (name mangling) that changes behavior.

Syntax | Meaning | Enforced?
-- | -- | --
name | Public API | n/a
_name | Internal. Don’t touch unless you’re the class or a subclass | Convention only
__name | Name-mangled to _ClassName__name | Renamed, not hidden

* **`_name (single underscore)`**: a convention meaning “internal, use at your own risk.” Python does not rename or restrict it. (Linters and from module import * do respect it.). This is like protected in Java/C++ etc.
* **`__name (double underscore)`**: triggers name mangling. Inside a class body, the compiler rewrites `__pin` to `_Account__pin`. The primary purpose is to prevent accidental name collisions in subclasses, not to provide security.

* `a.__pin` fails because the attribute was never stored under that name. The rewrite happens at compile time, so the real name is `_Account__pin`.


### Why mangling exists (subclass collision example):
* Without mangling, Child would silently overwrite Base’s attribute.
* Key insight: double underscore is not a security feature. For API discipline, use _single plus properties.
```python
class Base:
    def __init__(self):
        self.__token = "base"     # _Base__token

class Child(Base):
    def __init__(self):
        super().__init__()
        self.__token = "child"    # _Child__token (separate attribute, no overwrite)
```

## 2. Properties: Controlled Access
A property lets a method be accessed like an attribute `obj.salary` instead of obj.salary()` 
- so you can add validation or computation without changing calling code.
- Defined with `@property (getter)` and `@<name>.setter`.
- Start with a plain public attribute, and upgrade to a property only when you need control. 
- Don’t write getters/setters upfront like in Java.
- The value lives in a backing attribute, conventionally `_name`.

```python
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self.salary = salary          # Goes through the setter, so validation runs at construction

    @property
    def salary(self):                 # Getter
        return self._salary

    @salary.setter
    def salary(self, value):          # Setter with validation
        if value < 0:
            raise ValueError("Salary cannot be negative")
        self._salary = value

    @property
    def annual_salary(self):          # Computed, read-only (no setter)
        return self.salary * 12


emp = Employee("Alice", 5000)

print(emp.salary)           # 5000
emp.salary = 6000           # Calls the setter
print(emp.annual_salary)    # 72000

emp.salary = -1             # ValueError: Salary cannot be negative
emp.annual_salary = 1       # AttributeError: no setter defined
```

### Advantages:
* Validation: reject bad state at assignment.
* Computed attributes: derive values on access so they never go stale.
* Read-only attributes: define a getter with no setter.
* Backward compatibility: emp.salary worked as a plain attribute before validation was added, and still works.

### Gotcha
The setter must write to a different name than the property, or it recurses infinitely
```python
@salary.setter
def salary(self, value):
    self.salary = value    # RecursionError: calls the setter again
```

