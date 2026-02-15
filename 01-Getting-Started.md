## 1. Install Python
* Download the installer from the [official website](https://www.python.org/downloads/).
* Ensure you check the box "Add Python to PATH" during installation.
* Verify your PATH variable:
```python
echo $PATH
```

## 2. Verify Installation
* Check the installed version
```python
python --version
```
* Test the interactive shell
```python
python
>>> quit() // to quit
```

## 3. VS Code Configuration
* Navigate to Extensions in VS Code.
* Install the `Python` extension (automatically includes Pylance).
* Install the `Jupyter` extension.
* Open Settings, search for `Python Terminal Execute In File Dir`, and enable it.


## 4. Run your First Script
* Create a folder named `python-for-ai` and open it in VS Code.
* Create a file named hello.py:
```python
print('Hello Bengaluru')
```
* Click the Run button (top right) or execute via terminal
```python
python hello.py
//use python3 if python doesn't work
```


## 5. Setup Virtual Environment
* Environments prevent version conflicts between different projects.
* Press `Cmd+Shift+P (Mac)` or `Ctrl+Shift+P (Windows)` and search for `Python: Create Environment`
* Select `.venv` and choose your preferred Python version.
* A `.venv` folder will be generated within your project directory.

## 6. Python Installer Package (pip)
* `pip` is the standard package manager for Python
* Allows to install and manage additional libraries
* Connects directly to the `Python Package Index (PyPI)`, a massive repository containing open-source Python packages.
* pip automatically handles dependencies; when you install a package, it checks for and installs any other packages required for it to run.
* We can use requirements.txt file also `pip install -r requirements.txt`


## 7. Working with pip
* The best practice is to use pip within a virtual environment to prevent package version conflicts between projects.
* The command to install is `pip install <package name>`
```python
pip install requests
```
* Go to .venv -> lib -> site-packages 
* We will see `requests` is available there
* To list down the installed packages
```python
pip list
```

## 8. Simple script (using installed package)
* We need to import the package after installing.
```python
import requests
response = requests.get('https://api.github.com/')
print(response.status_code)
```

## 9. Interactive Python
* Install the package `pip install ipykernel`
* Go to vscode settings
* Search for `execute selection`
* tick mark the `Jupyter > inteactive` window when pressing `shift+enter`
* Then select a line in the file, press shift+enter
* It will open another window and display the results.


## 10. Python indentation rule
* Indentation is part of the syntax in Python (not for readability)
* We need to use consistent indentation within a block
* Though we can use any number of spaces, python standard (PEP8) strictly recommends 4 spaces
* Do not use `Tabs` prefer to use only spaces to avoid errors
* Indentation is required for the statements ending in a colon (:) these are blocks
```python
if True:
    print("This is indented") # Correct
print("This is not")
```