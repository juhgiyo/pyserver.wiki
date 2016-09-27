`pyserver` is based on [python asyncore](https://docs.python.org/2/library/asyncore.html) module.
The python `asyncore` controls all the `asyncore` implementations by `asyncore.loop()`. 
(_Please check [python asyncore](https://docs.python.org/2/library/asyncore.html) for more detail._)

The `pyserver` contains `AsyncoreController` implementation to automatically add/remove the new asyncore instance to `asyncore.loop()`. So the user does NOT have to worry about controlling the `asyncore.loop()` at all when TCP/UDP client/server is created.

However when terminating the application, it is important to call below functions before the termination in order to gracefully terminate all the asyncore module:

```python
from pyserver.network import *

...

# When terminating the application
AsyncoreController.instance().stop()
AsyncoreController.instance().join()
```
