```lua
All(table, predicate: function[any -> bool](optional)) -> bool
```

Returns `true` if all values in the table matches the given predicate (if the `predicate` function returns `true` when the value is passed to it), `false` otherwise.  
If `predicate` is not supplied, returns `true` if all table values are equal to `true`, `false` otherwise.

## Example
```lua
-- Check if all numbers are odd
local numbers = {2, 20, 100, 1}
local anyIsOdd = All(function(x) return IsOdd(x) end, numbers)
print(anyIsOdd)    -- Prints "false"
```

```lua
-- Check if all numbers are odd
local numbers = {3, 5, 15}
local anyIsOdd = All(function(x) return IsOdd(x) end, numbers)
print(anyIsOdd)    -- Prints "true"
```

```lua
-- Check if all entities have full health
local allAtFullHealth = All(function(x) return x:GetHealth() == x:GetMaxHealth() end, ents.GetAll())
print(allAtFullHealth)
```

## See also
* [`One()`](One)
* [`Few()`](Few)
* [`Count()`](Count)
* [`Any()`](Any)
* [`None()`](None)
