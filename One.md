```lua
One({any}, predicate: function[any -> bool](optional)) -> bool
```

Returns `true` if only value of the table matches the given predicate
(if the `predicate` function returns `true` when the value is passed to it).  
If `predicate` is not supplied, returns `true` if only one table value is equal to `true`.

## Example
```lua
-- Check if there is only one odd number
local numbers = {2, 20, 100, 1}
local one = One(function(x) return IsOdd(x) end, numbers)
print(one)    -- true
```

## See also
* [`Few()`](Few)
* [`Count()`](Count)
* [`All()`](All)
* [`Any()`](Any)
* [`None()`](None)
