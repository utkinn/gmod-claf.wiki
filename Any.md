```lua
Any({any}, predicate: function[any -> bool](optional)) -> bool
```

Returns `true` if any value in the table matches the given predicate (if the `predicate` function returns `true` when the value is passed to it), `false` otherwise.  
If `predicate` is not supplied, returns `true` if any table value is equal to `true`, `false` otherwise.

## Example
```lua
-- Check if there is odd number in the table
local numbers = {2, 20, 100, 1}
local anyIsOdd = Any(numbers, function(x) return IsOdd(x) end)
print(anyIsOdd)    -- Prints "true"
```

```lua
-- Check if there is any odd number in the table
local numbers = {2, 20, 660}
local anyIsOdd = Any(numbers, function(x) return IsOdd(x) end)
print(anyIsOdd)    -- Prints "false"
```

```lua
-- Check if any player is dead
local anyIsDead = Any(player.GetAll(), function(x) return not x:IsAlive() end)
print(anyIsDead)
```

## See also
* [`One()`](One)
* [`Few()`](Few)
* [`Count()`](Count)
* [`All()`](All)
* [`None()`](None)
