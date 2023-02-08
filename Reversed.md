```lua
Reversed<T>(t: {T}) -> {T}
```

Alias of [table.Reverse](https://wiki.facepunch.com/gmod/table.Reverse) that can be used with [`Pipe()`](Pipe).

## Example

```lua
local result = Pipe({ 1, 2, 3 })
    :Map(function(x) return x + 1 end)
    :Reversed()
    :ToTable()
PrintTable(result)
-- Prints 4, 3, 2
```