http://pydoit.org

```ipython
In [1]: pip install doit
```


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
In [2]: !doit -f doIt1.py
.    hello

In [3]: %edit -x hello.txt
```

# Used By
* https://github.com/getnikola/nikola