```lua
f(string) -> string
```

`f()` replaces templates with variable names by coresponding values in a string and returns the result.  
A template looks like "`{foo}`", where `foo` is the variable name which value you want to insert into the string.  
For better code, omit braces when calling this function
```lua
f'foo = {foo}'
-- is better than
f('foo = {foo}')
```
unless you want to load a string from variable
```lua
local str = '2 + 2 = {result}'
local result = 2 + 2
f(str)
```
or concatenate the source string with `..`:
```lua
local three = '3'
local nine = 9
f(three..' * '..three..' = {nine}')
```

`f()` works exactly as `f''` literal in Python.

## Example

```lua
local name = 'John'
print(f'Hello, my name is {name}')
-- Prints 'Hello, my name is John'
```