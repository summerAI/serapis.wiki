## Initialisation

### Errors during `pip install`

* If you see `OSError: [Errno 13] Permission denied: '/lib/...` when installing packages inside your virtual environment, simply change your working directory (e.g. `cd ..`) and run `pip` again. 