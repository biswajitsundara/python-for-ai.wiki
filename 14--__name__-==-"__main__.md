if __name__ == "__main__": is a guard that lets a Python file know whether it is being run directly or imported as a module by another file. 
- It controls which code runs in each case.

## 1. How it works
Every Python file has a built-in variable called __name__:

* If you run the file directly (python myfile.py), Python sets __name__ to "__main__".
* If another file imports it (import myfile), __name__ is set to the module’s name ("myfile").

So the if block only runs when the file is executed directly, not when it’s imported.


## 2. Running the file directly
```python
# greet.py
def say_hello(name):
    print(f"Hello, {name}!")

if __name__ == "__main__":
    say_hello("World")
```
Running python `greet.py` prints:

```text
Hello, World!
```

## 3. Importing the file
```python
# hello.py
import greet

greet.say_hello("Alice")
```

Running python `hello.py` prints:

```text
Hello, Alice!
```
* hello.py imports greet.py and calls say_hello("Alice").
* The say_hello("World") call inside greet.py does not run, because __name__ is "greet" during the import, not "__main__".

## 4. Importing without the __main__ check
If we leave out the if __name__ == "__main__": guard, the top-level code runs as soon as the file is imported:

```python
# greet.py
def say_hello(name):
    print(f"Hello, {name}!")

say_hello("World")
```
```python
# hello.py
import greet

greet.say_hello("Alice")
```
Running `python hello.py` now prints both lines:

```text
Hello, World!
Hello, Alice!
```
The first line is an unwanted side effect of the import.

## 5. Why it’s useful

Without the guard, any top-level code in your file runs the moment someone imports it. The guard lets you:

* Reuse functions and classes from the file without side effects
* Put test code, demos, or a command-line entry point in the same file
* Keep scripts and libraries in one place

## 6. Common pattern
```python
def main():
    # your program's logic here
    ...

if __name__ == "__main__":
    main()
```

