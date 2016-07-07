http://pydoit.org

```python
def task_hello():
    """hello"""
``
    def python_hello(targets):
        with open(targets[0], "w+") as output:
            output.write(str(targets)+"\n")
            output.write("Python says Hello World!!!\n")

    return {
        'actions': [python_hello],
        'targets': ["hello.txt"],
        }
```

```bash
!doit -f doIt1.py
.    hello

%edit -x hello.txt
```