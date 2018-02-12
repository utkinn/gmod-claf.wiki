```lua
Few({any}, predicate: function[any -> bool](optional)) -> bool
```

Returns `true` if few values (strictly more than one) of the table matches the given predicate
(if the `predicate` function returns `true` when the value is passed to it).  
If `predicate` is not supplied, returns `true` if few table values are equal to `true`.

## Example
```lua
-- Check if there are few odd numbers
local numbers = {2, 20, 100, 1}
local few = Few(function(x) return IsOdd(x) end, numbers)
print(few)    -- false (there must be strictly more than one odd number to be true)
```

## See also
* [`One()`](One)
* [`Count()`](Count)
* [`All()`](All)
* [`Any()`](Any)
* [`None()`](None)
