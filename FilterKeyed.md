```lua
FilterKeyed({any}, predicate: function[any, any -> bool]) -> {any}
```

Filters the provided keyed table.  
A key-value pair is kept if the `predicate` function returns `true` when the key and value are passed to it.  
Source table is not modified. This function returns the modified table copy.

## Example
```lua
-- Keep even numbers only
local strings = { A = 'blabla', B = 'foo' }
local filtered = FilterKeyed(players, function(k, v) (return string.len(v) == 3) end)
PrintTable(filtered)

--[[ Output:
B    =   'foo'
]]
```

## See also
* [`Filter()`](Filter) - for filtering sequential (non-keyed) tables.
