# Class

## _class_ `Dict_(dictionary: dict = {}, types: list[list[Type[Union[int, str, float, bool, tuple]]], Any] = None)`
Create a `Dict_` object to replace `dict` type.
- `dictionary` : _dict_ -> A optional lambda dictionary input by the user.
- `types` : _list_ -> A optional list to allow key and value types. 
- - Ex : 
```python
Dict_(types=[[str], bool]) #allow str type for dictionary key | allow bool type for dictionary value
```
**Exception** :
- `DictError` : raise if the parameter `dictionary` is not a dict type.
- `DictTypeKeyError` : raise if a type key is not in the parameter `types[0]`.
- `DictTypeValueError` : raise if a type value is not in the parameter `types`. 




### _func_ `get(key: Union[list[Union[str, int, tuple, float, bool]]])`
Return a value from a list of keys.
- key : _list_ -> A list of keys to `Dict_` object
```python
myDict = Dict_({'key1': 'value1', 'key2': {'key3': 'value2'}})
print(myDict.get(['key1'])) #print : 'value1'
print(myDict.get(['key2', 'key3'])) #print : 'value2'
```
**Exception** :
- `DictKeyError` : raise if a key is not found




### _func_ `set(key: Union[list[Union[str, int, tuple, float, bool]]], value: Any)`
Update/create a value from a key in immutable `Dict_`
- key : _list_ -> A list keys to `Dict_` object
- value : _list_ -> A value to `Dict_` object
```python
myDict = Dict_(dictionary={'key1': {'key2': False}}, types=[[str], bool])
myDict.set(['key1', 'key2'], True) #update the key 'key2' with 'True' value
myDict.set(['key1', 'newKey'], 100) #create a new key 'newKey' with '100' value

```
**Exception** : 
- `DictTypeKeyError` : raise if a type key is not in the parameter `types[0]` from `Dict_` object.
- `DictTypeValueError` : raise if a type value is not in the parameter `types` from `Dict_` object.



### _property_ `dict_`
Return a dict (mutable if all other value in the dict is not an immutable class)
```python
myDict = Dict_({'key1': 'value1'})
print(myDict.dict_) #print : '{'key1': 'value1'}'

myDict2 = Dict_({'key2': Dict_({'key3': 'value3'})})
print(myDict2.dict_) #print : '{'key2': <immutableType.Dict.Dict_ object at ...>}) the value of key 'key2' is an immuable class
```
It is possible to change the contents of the dictionary if it does not contain an immutable object.
Ex : 
```python
myDict2 = Dict_({'key2': Dict_({'key3': 'value3'})})

print(myDict2.dict_['key2']) # print : <immutableType.Dict.Dict_ object at ...>
myDict2.set(myDict2.dict_['key2', 'key3'], 1) #raise an error

myDict2.dict_['key2']['key3'] = 3 #not raise any error because is a dict type and not an Dict_ object
```





## _class_ `List_(_list: list[Any] = [], types: list[type] = None)`
Create a `List_` object to replace `list` type.
- `_list`: _list_ -> A list.
- `types`: _list_ -> A list fill in types allowed in the `_list`.
- - Ex : 
```python
List_([1, 2, 3, True], types=[int, bool]) # Allowed 'int' and 'bool' types in the list
```
**Exception** :
- `ListError` : raise if the parameter `_list` is not a list type.
- `ListTypeError` : raise if an argument type is not in `types`.


### _property_ `list_`
Return a list (mutable if all other value in the list is not an immutable class)
**Exception** :
- `ListError` : raise if the setter is not a list
- `ListTypeError` raise if an argument type is not in `types`.



