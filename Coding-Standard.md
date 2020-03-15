The coding standard as described by the official python web page:
https://www.python.org/dev/peps/pep-0008/
<br>
## The structure of this site is as follows:

###  feature
- specification
```
example
 ```

***

## Naming Conventions
### Variables
- lowercase, divided by an underscore ('_'). Avoid too general names.
``` python
user_first_name = 'Jan'
user_last_name = 'Kowalski'
user_age = 32
``` 

### Funtions
- lowercase, divided by an underscore.
``` python
def do_something_useful():
    return 'ok'
```

### Classes
- Class names should follow the UpperCaseCamelCase convention
``` python
class TheMostImportantClass():
    def __init__(self):
```

***

###  Identations
- use **one single tab** or **four spaces** for new identation
```python
while (True):
    if (not False):
        return True
```

### Line Length
- use a maximum of **72 characters** per line
``` python
if (123456789987654321123456789 == 123456789987654321123456789 \
    and 987654321987654321 != 123456789987654321):
    print(True)
```

### Line Breaks
- break a line **before** a binary operation
``` python
delta = (b**2
         - 4*a*c
         + 0)
``` 

### Blank Lines
- **Two blank lines** between functions and **one blank line** to seperate functions
``` python
def function1():
    return 'doing something'


def function2():
    return 'also doing something'


fun1 = function1() # variable section 
fun2 = function2()

print(fun1) # print section
print(fun2)
``` 

### Imports
- Always on top of the script, always in new lines
``` python
import os
import tensorflow as ts
import numpy as np
from scipy import *
``` 

