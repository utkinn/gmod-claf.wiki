```lua
None({any}, predicate: function[any -> bool](optional)) -> bool
```

Returns `true` if no values in the table matches the given predicate (if the `predicate` function returns `true` when the value is passed to it), `false` otherwise.  
If `predicate` is not supplied, returns `true` if no table values are equal to `true`, `false` otherwise.

## Example
```lua
-- Check if there is no odd numbers
local numbers = {2, 20, 100, 1}
local noneIsOdd = None(numbers, function(x) return IsOdd(x) end)
print(noneIsOdd)    -- Prints "false"
```

```lua
-- Check if there is no even numbers
local numbers = {3, 5, 15}
local noneIsEven = None(numbers, function(x) return IsEven(x) end)
print(noneIsEven)    -- Prints "true"
```

## See also
* [`One()`](One)
* [`Few()`](Few)
* [`Count()`](Count)
* [`All()`](All)
* [`Any()`](Any)
