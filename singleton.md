`pyserver` also has a `singleton` container. When creating `singleton` class, it can be simply done by adding an annotation:

```python
from pyserver.util import *
... 

@Singleton
class TempSingletonClass(object):
    def __init__(self):
       self.text = 'Hello World'
   
    def touch(self):
       print self.text

...

TempSingletonClass.Instance().touch() # 'Hello World'
```

_* Note that the Singleton class must not have any mandatory argument for the contructor! *_