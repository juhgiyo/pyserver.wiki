`OrEvent` is the `event` which waits multiple events and raised the event when any of registered events is raised!

The usage is simple as below:


```python
from pyserver.util import *
from threading import *
... 

errorEvent = Event()
successEvent = Event()

...

# wait any of errorEvent or successEvent to be raised indefinitely
OrEvent(errorEvent, successEvent).wait()

...

warningEvent = Event()

...

# wait any of errorEvent, successEvent, or warningEvent to be raised for 10 seconds
OrEvent(errorEvent, successEvent, warningEvent).wait(10.0)

```
