Pyaddict was created to provide you with an exception-free, type-safe list experience. While the main benefits of this library lie in the JDict class, JList happily helps you out in some edge cases.

# Prologue
While JList might seem redundant in some examples, keep in mind that mypy/pylint & intellisense always know, what you're working with. Ensuring type safety by using normal lists is verbose & makes your code unreadable.

## You worry about IndexOutOfRange exceptions
This is the major advantage of using JLists

```python
from pyaddict import JList, JDict

teams = [ { "name": "Liverpool" }, { "name": "Chelsea" } ]
teams2 = [ { "name": "Manchester City" } ] # opponent is not known yet, and the API decided to return a list of teams

jlist = JList(teams)
jlist2 = JList(teams2)

## with normal lists
try:
    print(teams2[1]["name"]) # IndexError: list index out of range
except IndexError as e:
    # here you can't even access the name of the team
    print(e)

# with JList
print(jlist2.ensureCast(1, JDict).optionalGet("name", str)) # None
```
(The full example can be found [here](/dxstiny/pyaddict/blob/main/examples/JList/indexing.py))

## You're dealing with nested lists
While you can handle this with normal lists, JList provides you with easier type safety

```python
from pyaddict import JList

array = [ [ 1, 2, 3 ], [ "4", "5", "6" ], "I'm not even a list" ]
jlist = JList(array)

# with normal lists
print(array[1][0]) # "4"

# with JList
print(jlist.ensureCast(1, JList).ensureCast(0, int)) # 4
```
(The full example can be found [here](/dxstiny/pyaddict/blob/main/examples/JList/nested.py))

## Your list contains different types
This is admittedly a rare edge case. However, you might at some point need to work with an array, that has an array with different types.

```python
from pyaddict import JList

array = [ 1, 2.0, "Hello", True, [ 1, 2, 3 ], { "a": 1, "b": 2 } ] # I hope you never have to use such a list
jlist = JList(array)

# with normal lists
print(array[1] + array[2]) # TypeError: unsupported operand type(s) for +: 'float' and 'str'

# with JList
print(jlist.ensureCast(1, str) + jlist.ensureCast(2, str)) # "2.0Hello"
```
(The full example can be found [here](/dxstiny/pyaddict/blob/main/examples/JList/different-types.py))
