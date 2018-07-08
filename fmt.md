```lua
fmt(string) -> string
```

`fmt()` replaces templates with variable names by coresponding values in a string and returns the result.  
A template looks like "`{foo}`", where `foo` is the variable name which value you want to insert into the string.  
For better code, omit braces when calling this function
```lua
fmt'foo = {foo}'
-- is better than
fmt('foo = {foo}')
```
unless you want to load a string from variable
```lua
local str = '2 + 2 = {result}'
local result = 2 + 2
fmt(str)
```
or concatenate the source string with `..`:
```lua
local three = '3'
local nine = 9
fmt(three..' * '..three..' = {nine}')
```

`fmt()` works exactly as `f''` literal in Python.

## Example

```lua
local name = 'John'
print(fmt'Hello, my name is {name}')
-- Prints 'Hello, my name is John'
```