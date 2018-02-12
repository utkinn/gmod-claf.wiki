```lua
Count({any}, predicate: function[any -> bool](optional)) -> number
```

Returns how many values of the table matches the given predicate
(if the `predicate` function returns `true` when the value is passed to it).  
If `predicate` is not supplied, counts how many table values are equal to `true`.

## Example
```lua
-- Check how many numbers are odd
local numbers = {2, 20, 100, 1, 3}
local odds = Count(function(x) return IsOdd(x) end, numbers)
print(odds)    -- 2
```
