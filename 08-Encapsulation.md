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


## 2. Private Methods
- Python has no `private` keyword. Methods follow the same two conventions as attributes 
* `_method` for internal use, `__method` for name-mangled.

### Single Underscore: Internal Helper (the default choice)
* Use `_method` for helpers that support the public API but shouldn’t be called from outside. 
* Subclasses can still use or override them.
```python
class Account:
    def __init__(self, balance):
        self._balance = balance

    def withdraw(self, amount):          # Public API
        self._validate(amount)
        self._balance -= amount
        return self._balance

    def _validate(self, amount):         # Internal helper
        if amount <= 0:
            raise ValueError("Amount must be positive")
        if amount > self._balance:
            raise ValueError("Insufficient funds")


a = Account(100)
print(a.withdraw(30))    # 70
print(a._validate(10))   # None (works, but you're calling internals)
```

### Double Underscore: Name-Mangled Method
`__method` is rewritten to `_ClassName__method`, so it is hard to call from outside and will not be overridden by a subclass method of the same name.
```python
class Account:
    def __audit(self):                   # Stored as _Account__audit
        return "audit log written"

    def close(self):
        return self.__audit()            # Resolves to self._Account__audit()


a = Account()
print(a.close())             # audit log written
print(a._Account__audit())   # audit log written (mangled name still reachable)
print(a.__audit())           # AttributeError: no attribute '__audit'
```

## 3. Why mangling exists

### Subclass collision example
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

### Mangling for Methods

- Protecting Internals from Overrides
- This is the real use case. A public method relies on a helper, and a subclass accidentally defines a method with the same name

```python
class Base:
    def run(self):
        return self._step()          # Single underscore: overridable

    def _step(self):
        return "base step"


class Child(Base):
    def _step(self):                 # Accidentally (or deliberately) overrides
        return "child step"


print(Child().run())    # child step  (Base.run() is now affected)
```
With mangling, the base class keeps calling its own helper:
```python
class Base:
    def run(self):
        return self.__step()         # Always resolves to _Base__step

    def __step(self):
        return "base step"


class Child(Base):
    def __step(self):                # Becomes _Child__step, a separate method
        return "child step"


print(Child().run())    # base step  (Base.run() is unaffected)
```


## 4. Properties: Controlled Access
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


## 5. Caching Property
- We can cache expensive computations
- For costly, unchanging derived values, use `functools.cached_property`
- It computes once per instance, then stores the result.
```python
from functools import cached_property

class Report:
    def __init__(self, data):
        self.data = data

    @cached_property
    def summary(self):
        print("Computing...")
        return sum(self.data)


r = Report([1, 2, 3])
print(r.summary)   # Computing... 6
print(r.summary)   # 6  (cached, no recomputation)
```

## 6. Takeaways
* Python has no true `private` or `protected`. Access control is by convention, not enforcement.
* `_name` is loosely similar to Java/TypeScript protected: intended for the class and its subclasses, but fully accessible from outside. Avoid touching it externally.
* `__name` is loosely similar to private, but only in effect: Python renames it to `_ClassName__name`, so `obj.__nam`e fails while `obj._ClassName__name` still works. It is not hidden.
* Use `_name` by default. Use `__name` only to prevent name collisions in subclasses, never as a security boundary.