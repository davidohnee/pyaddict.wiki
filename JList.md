Pyaddict was created to provide you with an exception-free, type-safe list experience. While the main benefits of this library lie in the JDict class, JList happily helps you out in some edge cases.

# Prologue
While JList might seem redundant in some examples, keep in mind that mypy/pylint & intellisense always know, what you're working with. Ensuring type safety by using normal lists is verbose & makes your code unreadable.

## You worry about IndexOutOfRange exceptions
This is the major advantage of using JLists

```python
from pyaddict import JList, JDict

gallery = [ "image.png", "otherImage.png" ]
gallery2 = [ ] # empty gallery :/

jlist = JList(gallery)
jlist2 = JList(gallery2)

# with normal lists
wallpaper = gallery[0] # "image.png"
print(wallpaper) # "image.png"
try:
    wallpaper = gallery2[0] # IndexError: list index out of range
except IndexError as e:
    print(e)

# JList can handle this
wallpaper = jlist.ensure(0, str) # "image.png"
print(wallpaper) # "image.png"
wallpaper = jlist2.ensure(0, str) # ""
print(wallpaper) # ""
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
