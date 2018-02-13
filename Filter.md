```lua
Filter({any}, predicate: function[any -> bool]) -> {any}
```

Filters the provided table.  
A value is kept if the `predicate` function returns `true` when the value is passed to it.  
Source table is not modified. This function returns the modified table copy.

## Example
```lua
-- Keep even numbers only
local numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
local numbers = Filter(numbers, function(x) return IsEven(x) end)
PrintTable(numbers)

--[[ Output:
2
4
6
8
10
]]
```

## See also
* [`FilterKeyed()`](FilterKeyed) - for filtering non-sequential (keyed) tables.
