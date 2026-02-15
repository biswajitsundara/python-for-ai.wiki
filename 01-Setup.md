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
```console
print('Hello Bengaluru')
```
* Click the Run button (top right) or execute via terminal
```console
python hello.py
//use python3 if python doesn't work
```


## 5. Setup Virtual Environment
* Environments prevent version conflicts between different projects.
* Press `Cmd+Shift+P (Mac)` or `Ctrl+Shift+P (Windows)` and search for `Python: Create Environment`
* Select `.venv` and choose your preferred Python version.
* A `.venv` folder will be generated within your project directory.

## 6. PIP
* `pip` is the standard package manager for Python
* Allows to install and manage additional libraries
* Connects directly to the `Python Package Index (PyPI)`, a massive repository containing open-source Python packages.
* pip automatically handles dependencies; when you install a package, it checks for and installs any other packages required for it to run.
* We can use requirements.txt file also `pip install -r requirements.txt`
* It is best practice to use pip within a virtual environment to ensure package versions do not conflict with other projects on your system.
* Example
```console
pip install requests
```
* Go to .venv -> lib -> site-packages 
* We will see `requests` is available there

## 7. Simple script (using installed package)
* We need to import the package after installing.
```python
import requests
response = requests.get('https://api.github.com/')
print(response.status_code)
```