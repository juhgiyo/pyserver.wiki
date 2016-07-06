`pyserver` is based on (python asyncore)[https://docs.python.org/2/library/asyncore.html] module.

The python `asyncore` controls all the `asyncore` implementations by `asyncore.loop()`. 

(_Please check (python asyncore)[https://docs.python.org/2/library/asyncore.html] for more detail_)

The `pyserver` contains `AsyncoreController` to automatically add/remove the new asyncore instance to `asyncore.loop()`.
So when terminating the application which uses `pyserver`, it is important to call below functions before the termination:

