# Immutable Python

Welcome to the Immutable module wiki!

Here you'll find the various classes and functions for transforming your types into immutable types.

## How does it work ?

You'll need to pass your variables into a type-specific class to use it immutably.

## supported types :

- bool
- str
- int
- tuple
- list
- dict

## Ex : 
```python
from immutableType import Str_

helloWorld = Str('Hello World !')

print(helloWorld.str_)
```

```python
>>> Hello World !
```

```python
helloWorld = 1234
```
```python
>>> Expected a string, got int
```
