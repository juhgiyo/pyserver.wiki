Enum is a class to represent Enumeration as C# or C++

The usage is simple as below:

```python
from pyserver.util.enum import *
# from pyserver.util import *
... 

State = Enum(['SUCCESS','FAIL'])

sentState = State.SUCCESS # sentState == int(0)

if sentState == State.FAIL:
   print 'Failed'
```
