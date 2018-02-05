```lua
Filter(predicate: function(any) -> bool, tables...) -> (table-of-any or table-of-tables)
```

Filters the provided tables.  
A value is kept if the `predicate` function returns `true` when the value is passed to it.  
Source tables are not modified. This function returns the modified table copy, if a single one is provided; otherwise returns a table of modified copies.

## Example
```lua
-- Keep even numbers only
local numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
numbers = Filter(function(x) return IsEven(x) end, numbers)
PrintTable(numbers)

--[[ Output:
2
4
6
8
10
]]
```