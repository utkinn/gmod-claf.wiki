```lua
Map({any}, editor: function[any -> any] | string) -> {any}
```

Applies the `editor` function to all elements of the provided table.  
If `editor` is a string, it will be used as a key to select a value from each element.
Source table is not modified. This function returns the modified table copy.

## Example

`Map()` with a function editor:

```lua
local numbers = {1, 2, 3, 4, 5}
local numbers = Map(numbers, function(x) return x * 2 end)
PrintTable(numbers)

--[[ Output:
2
4
6
8
10
]]
```

`Map()` with a key editor:

```lua
local boxesOfNumbers = { { x = 1 }, { x = 2 }, { x = 3 } }
local numbers = Map(boxesOfNumbers, 'x')
assert(string.concat(numbers) == string.concat({ 1, 2, 3 }))
```
