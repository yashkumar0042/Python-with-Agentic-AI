
# Module 1 — Python Introduction & Setup

## 1. Python Overview

Python is a high-level, general-purpose programming language known for its simple syntax and readability.

It is widely used in:

* Web development
* Automation
* DevOps
* Data engineering
* Data analytics
* Machine learning
* Artificial intelligence
* Generative AI
* Agentic AI
* Scripting
* API development
* Testing
* Cloud automation

Python is popular because developers can write powerful programs using relatively less code compared with many other languages.

Example:

```python
print("Hello, Python!")
```

This single line displays text on the screen.

---

## 2. Why Python is Popular

### Simple Syntax

Python syntax is designed to be easy to read.

Example:

```python
name = "Rahul"

print(name)
```

### Dynamically Typed

You do not need to explicitly define the datatype of every variable.

```python
name = "Rahul"
age = 30
salary = 85000.50
```

Python automatically determines the datatype.

### Large Ecosystem

Python has thousands of external libraries available for different use cases.

Examples:

```text
requests
pandas
numpy
fastapi
flask
openai
langchain
langgraph
pydantic
```

### Cross-Platform

Python applications can run on:

* Windows
* Linux
* macOS
* Cloud environments
* Docker containers
* Virtual machines

### Strong Community

Python has one of the largest developer communities, making it easy to find:

* Documentation
* Examples
* Libraries
* Tutorials
* Community support

---

# 3. Python Use Cases

## Web Development

Python can be used to build web applications and APIs.

Popular frameworks:

* Django
* Flask
* FastAPI

Example:

```python
from fastapi import FastAPI

app = FastAPI()
```

---

## Automation

Python is widely used for repetitive task automation.

Examples:

* File processing
* Server automation
* Cloud automation
* Report generation
* Sending emails
* API calls
* Log analysis

Example:

```python
import os

files = os.listdir(".")

print(files)
```

---

## Data Engineering

Python is frequently used for:

* ETL pipelines
* Data transformation
* Data validation
* API ingestion
* Batch processing
* Cloud data pipelines

Common libraries and platforms:

```text
pandas
PySpark
Airflow
Databricks
BigQuery
AWS Lambda
Azure Functions
```

---

## Artificial Intelligence

Python is one of the primary languages used for AI development.

Popular libraries include:

```text
PyTorch
TensorFlow
Transformers
OpenAI SDK
LangChain
LangGraph
Pydantic
```

---

# 4. Why Python for Agentic AI

Python is especially suitable for Agentic AI because an AI agent usually needs to perform actions beyond generating text.

For example, an AI agent may need to:

```text
Receive user request
        ↓
Understand the task
        ↓
Call an API
        ↓
Read a database
        ↓
Search documents
        ↓
Execute a Python function
        ↓
Analyze results
        ↓
Return the response
```

Python provides libraries for each of these tasks.

Example:

```python
def get_weather(city):
    return f"Weather information for {city}"
```

Later, this Python function could be exposed as a tool to an AI agent.

---

# 5. Python Versions

Python has evolved through many versions.

Today, Python 3 is the standard version used for application development.

To check the installed Python version:

```bash
python --version
```

or:

```bash
python3 --version
```

Example output:

```text
Python 3.x.x
```

For this course, always use Python 3.

---

# 6. Installing Python

## Windows

Download Python from the official Python website.

During installation, enable:

```text
Add Python to PATH
```

This is important because it allows Python commands to run directly from Command Prompt or PowerShell.

After installation:

```bash
python --version
```

---

## macOS

Check whether Python is available:

```bash
python3 --version
```

Python can also be installed using tools such as Homebrew.

Example:

```bash
brew install python
```

---

## Linux

Check Python:

```bash
python3 --version
```

For Ubuntu-based systems:

```bash
sudo apt update
sudo apt install python3
```

Install pip if required:

```bash
sudo apt install python3-pip
```

---

# 7. Verify Python Installation

Open:

```text
Command Prompt
PowerShell
Terminal
```

Run:

```bash
python --version
```

or:

```bash
python3 --version
```

You can also start Python directly:

```bash
python
```

Example:

```text
Python 3.x.x
>>>
```

The `>>>` symbol means that the Python interactive interpreter is ready.

---

# 8. Python Interpreter

Python is generally considered an interpreted programming language.

A Python interpreter reads and executes Python instructions.

Suppose we write:

```python
print("Hello")
```

The interpreter processes the instruction and produces:

```text
Hello
```

---

# 9. Python Interactive Mode

Run:

```bash
python
```

The interactive Python shell opens.

Example:

```python
>>> 10 + 20
30
```

Another example:

```python
>>> name = "Python"
>>> print(name)
Python
```

Interactive mode is useful for:

* Quick testing
* Learning syntax
* Testing expressions
* Debugging simple code
* Experimenting with libraries

Exit using:

```python
exit()
```

---

# 10. Python Scripts

For larger programs, Python code is written inside files.

Python files normally use the extension:

```text
.py
```

Example:

```text
hello.py
```

Content:

```python
print("Hello Python")
print("Welcome to Agentic AI")
```

Run the program:

```bash
python hello.py
```

Output:

```text
Hello Python
Welcome to Agentic AI
```

---

# 11. Your First Python Program

Create:

```text
first_program.py
```

Add:

```python
print("Hello World")
print("I am learning Python")
print("My goal is to learn Agentic AI")
```

Run:

```bash
python first_program.py
```

Output:

```text
Hello World
I am learning Python
My goal is to learn Agentic AI
```

---

# 12. VS Code Setup

Visual Studio Code is one of the most popular editors for Python development.

Install:

```text
Visual Studio Code
```

After installation, install the Python extension.

Open:

```text
VS Code
→ Extensions
→ Search "Python"
→ Install Python extension
```

---

# 13. Create a Python Project in VS Code

Create a folder:

```text
python-agentic-ai
```

Open this folder in VS Code.

Create:

```text
main.py
```

Add:

```python
print("Python project started")
```

Run from the terminal:

```bash
python main.py
```

---

# 14. Selecting the Python Interpreter in VS Code

Sometimes multiple Python versions or virtual environments may be available.

In VS Code:

```text
Ctrl + Shift + P
```

Search:

```text
Python: Select Interpreter
```

Select the required interpreter.

For example:

```text
Python 3.x.x
```

or later:

```text
.venv
```

Selecting the correct interpreter is very important when working with external Python packages.

---

# 15. Running Python in VS Code

There are multiple ways.

## Run Button

Click the Run button.

## Terminal

```bash
python main.py
```

## Right Click

Right-click inside the Python file and select:

```text
Run Python File in Terminal
```

---

# 16. Jupyter Notebook

Jupyter Notebook allows Python code to run in separate cells.

It is particularly useful for:

* Learning
* Experimentation
* Data analysis
* Machine learning
* AI
* Prompt experimentation
* Testing LLM APIs

A notebook usually uses:

```text
.ipynb
```

extension.

Example:

```text
python_basics.ipynb
```

---

# 17. Installing Jupyter

Using pip:

```bash
pip install notebook
```

Run:

```bash
jupyter notebook
```

Alternatively:

```bash
pip install jupyterlab
```

Then:

```bash
jupyter lab
```

---

# 18. Jupyter Notebook Cells

A notebook contains multiple cells.

Cell 1:

```python
name = "Python"
```

Cell 2:

```python
print(name)
```

Output:

```text
Python
```

Variables created in one executed cell can usually be used in another cell during the same notebook session.

---

# 19. Python Script vs Jupyter Notebook

## Python Script

File:

```text
main.py
```

Best for:

* Applications
* APIs
* Automation
* Production code
* AI agents
* Backend systems

## Jupyter Notebook

File:

```text
notebook.ipynb
```

Best for:

* Learning
* Experiments
* Data analysis
* Model testing
* Prompt testing
* Quick prototypes

During this course, both can be used.

However, production Agentic AI applications will normally use regular Python projects.

---

# 20. Introduction to pip

`pip` is Python's package installer.

It allows developers to install external libraries.

Check pip:

```bash
pip --version
```

Example:

```text
pip 2x.x.x
```

---

# 21. Installing a Python Package

Suppose we want to make HTTP API calls.

Install:

```bash
pip install requests
```

Now use it:

```python
import requests
```

---

# 22. Checking Installed Packages

Run:

```bash
pip list
```

Example:

```text
Package       Version
------------- -------
pip           ...
requests      ...
```

---

# 23. Installing a Specific Package Version

Syntax:

```bash
pip install package-name==version
```

Example:

```bash
pip install requests==2.32.3
```

This is useful when a project requires a specific library version.

---

# 24. Updating a Package

Example:

```bash
pip install --upgrade requests
```

---

# 25. Removing a Package

Example:

```bash
pip uninstall requests
```

---

# 26. Why Virtual Environments Are Required

Suppose we have two projects.

Project A requires:

```text
Library X version 1
```

Project B requires:

```text
Library X version 2
```

Installing everything globally can create dependency conflicts.

Virtual environments solve this problem.

Each project gets its own isolated Python environment.

Conceptually:

```text
Computer
│
├── Project A
│   └── Virtual Environment
│       └── Packages for Project A
│
└── Project B
    └── Virtual Environment
        └── Packages for Project B
```

---

# 27. Creating a Virtual Environment

Python provides the built-in:

```text
venv
```

module.

Create:

```bash
python -m venv .venv
```

This creates:

```text
.venv/
```

inside the project.

---

# 28. Activating Virtual Environment

## Windows Command Prompt

```bash
.venv\Scripts\activate
```

## Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1
```

## macOS/Linux

```bash
source .venv/bin/activate
```

After activation, terminal may display:

```text
(.venv)
```

Example:

```text
(.venv) C:\python-agentic-ai>
```

---

# 29. Installing Packages Inside Virtual Environment

Once activated:

```bash
pip install requests
```

The package is installed only inside that project's environment.

Check:

```bash
pip list
```

---

# 30. Deactivating Virtual Environment

Run:

```bash
deactivate
```

The terminal returns to the normal system environment.

---

# 31. requirements.txt

A Python project normally stores its dependencies inside:

```text
requirements.txt
```

Generate:

```bash
pip freeze > requirements.txt
```

Example:

```text
requests==2.x.x
python-dotenv==1.x.x
pydantic==2.x.x
```

A new developer can install everything using:

```bash
pip install -r requirements.txt
```

---

# 32. Why requirements.txt Is Important

Without a dependency file, developers may install different versions of packages.

For example:

Developer A:

```text
requests 2.30
```

Developer B:

```text
requests 2.32
```

This can sometimes create unexpected behavior.

A dependency file helps maintain consistent environments.

---

# 33. Basic Python Project Setup

Start with:

```text
python-agentic-ai/
│
├── main.py
│
├── requirements.txt
│
├── .gitignore
│
└── .venv/
```

Later we can expand it to:

```text
python-agentic-ai/
│
├── main.py
│
├── config/
│
├── tools/
│
├── agents/
│
├── services/
│
├── utils/
│
├── data/
│
├── tests/
│
├── .env
│
├── .gitignore
│
└── requirements.txt
```

---

# 34. Understanding main.py

`main.py` is commonly used as the starting point of an application.

Example:

```python
print("Starting application...")
```

Later:

```python
def main():
    print("Starting AI Agent")


if __name__ == "__main__":
    main()
```

The meaning of `__name__` will be covered later when discussing modules.

---

# 35. Create the Course Project

Create:

```text
python-agentic-ai-course
```

Inside it:

```text
python-agentic-ai-course/
│
├── main.py
├── requirements.txt
└── .gitignore
```

Create virtual environment:

```bash
python -m venv .venv
```

Activate it.

Windows:

```bash
.venv\Scripts\activate
```

Install:

```bash
pip install requests
```

Create dependency file:

```bash
pip freeze > requirements.txt
```

---

# 36. .gitignore

We normally do not commit the virtual environment into Git.

Create:

```text
.gitignore
```

Add:

```text
.venv/
__pycache__/
.env
```

Later `.env` will store confidential values such as:

```text
OPENAI_API_KEY
GOOGLE_API_KEY
DATABASE_PASSWORD
```

These should not be committed to source control.

---

# 37. Basic Development Workflow

A typical Python development workflow looks like:

```text
Create Project
      ↓
Create Virtual Environment
      ↓
Activate Environment
      ↓
Install Packages
      ↓
Write Python Code
      ↓
Run Program
      ↓
Test Program
      ↓
Update Dependencies
```

Commands:

```bash
mkdir python-agentic-ai
cd python-agentic-ai

python -m venv .venv
```

Activate it and then:

```bash
pip install requests
pip freeze > requirements.txt
```

Create:

```text
main.py
```

Add:

```python
print("Python environment successfully configured")
```

Run:

```bash
python main.py
```

---

# 38. Common Setup Problems

## Python Command Not Found

Example:

```text
python is not recognized
```

Possible reasons:

* Python is not installed
* Python is not added to PATH
* Terminal needs to be restarted

Try:

```bash
python3 --version
```

---

## pip Command Not Found

Try:

```bash
python -m pip --version
```

Install package using:

```bash
python -m pip install requests
```

This approach is often more reliable because it explicitly uses pip associated with that Python installation.

---

## Wrong Python Interpreter

Suppose package is installed but VS Code shows:

```text
ModuleNotFoundError
```

The likely issue is that VS Code is using a different Python interpreter.

Select:

```text
Python: Select Interpreter
```

Choose:

```text
.venv
```

---

# 39. Python Execution Flow

Suppose:

```python
print("Step 1")
print("Step 2")
print("Step 3")
```

Python normally executes statements from top to bottom.

Output:

```text
Step 1
Step 2
Step 3
```

Understanding program execution order becomes important when we later work with:

* Conditions
* Loops
* Functions
* APIs
* AI agents
* Tool execution workflows

---

# 40. First Practical Program

Create:

```text
student.py
```

Code:

```python
print("================================")
print("Python with Agentic AI Course")
print("================================")

name = input("Enter your name: ")
technology = input("Enter your current technology: ")

print()
print("Student Details")
print("----------------")
print("Name:", name)
print("Technology:", technology)
print("Course: Python with Agentic AI")
```

Example:

```text
================================
Python with Agentic AI Course
================================
Enter your name: Rahul
Enter your current technology: DevOps

Student Details
----------------
Name: Rahul
Technology: DevOps
Course: Python with Agentic AI
```

---

# 41. Module 1 Practical Exercise

Create a new project:

```text
ai-course
```

Perform the following tasks:

1. Create the project directory.
2. Create a virtual environment.
3. Activate the environment.
4. Install the `requests` package.
5. Create `requirements.txt`.
6. Create `main.py`.
7. Create `.gitignore`.
8. Write a Python program displaying student information.
9. Execute the program from the terminal.

Expected structure:

```text
ai-course/
│
├── main.py
├── requirements.txt
├── .gitignore
└── .venv/
```

---

# 42. Module 1 Mini Program

Create:

```text
main.py
```

```python
print("=" * 40)
print("Python Development Environment")
print("=" * 40)

name = input("Enter developer name: ")
role = input("Enter your role: ")
goal = input("What do you want to learn? ")

print("\nDeveloper Profile")
print("-" * 40)

print(f"Name       : {name}")
print(f"Role       : {role}")
print(f"Goal       : {goal}")
print("Environment: Python")
print("Status     : Setup Completed")

print("-" * 40)
print("Ready to start Python programming!")
```

Example output:

```text
========================================
Python Development Environment
========================================

Enter developer name: Rahul
Enter your role: DevOps Engineer
What do you want to learn? Agentic AI

Developer Profile
----------------------------------------
Name       : Rahul
Role       : DevOps Engineer
Goal       : Agentic AI
Environment: Python
Status     : Setup Completed
----------------------------------------
Ready to start Python programming!
```

---

# Module 1 Summary

After completing this module, students should be able to:

* Understand what Python is
* Identify common Python use cases
* Understand why Python is important for Agentic AI
* Install Python
* Verify Python installation
* Use the Python interpreter
* Create `.py` files
* Run Python scripts
* Configure VS Code
* Use Jupyter Notebook
* Understand `pip`
* Install Python packages
* Create virtual environments
* Activate and deactivate virtual environments
* Create `requirements.txt`
* Understand a basic Python project structure
* Create and run their first Python project

The next logical module would be **Module 2 — Python Basics**, where we can go deeply into syntax, variables, data types, input/output, type conversion, and operators with examples and a complete end-of-module program.
