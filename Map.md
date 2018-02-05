```lua
Map(editor: function(any) -> any, tables...) -> (table-of-any or table-of-tables)
```

Applies the `editor` function to all elements of the provided tables.  
Source tables are not modified. This function returns the modified table copy, if a single one is provided; otherwise returns a table of modified copies.

## Example
```lua
local numbers = {1, 2, 3, 4, 5}
numbers = Map(function(x) return x * 2 end, numbers)
PrintTable(numbers)

--[[ Output:
2
4
6
8
10
]]
```