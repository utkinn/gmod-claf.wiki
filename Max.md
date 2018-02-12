```lua
Max({any}) -> any
```

Returns the maximal value from the table.

## Example
```lua
local numbers = {5, 35, 73, 75}
local max = Max(numbers)
print(max)    -- 75
```

```lua
local words = {'sky', 'sun', 'entity'}
local last = Max(words)
print(last)    -- sun
```
