```lua
Map({any}, editor: function[any -> any]) -> {any}
```

Applies the `editor` function to all elements of the provided table.  
Source table is not modified. This function returns the modified table copy.

## Example
```lua
local numbers = {1, 2, 3, 4, 5}
local numbers = Map(numbers, function(x) return x * 2 end)
PrintTable(numbers)

--[[ Output:
2
4
6
8
10
]]
```
