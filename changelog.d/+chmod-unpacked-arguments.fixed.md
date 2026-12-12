Fix crash on `os.chmod()` calls that may pass the mode in `*args` or `**kwargs`, such as `os.chmod(*args)`
