```lua
SortedDesc<T>(source: {T}, sorter?: function[T, T -> bool]) -> {T}
```

Returns a reversed sorted copy of a table. By default, the values are compared with the "<" operator. You can specify a custom `sorter` function in a form of:
```lua
function sorter(a, b)
    return a < b
end
```
If sorter returns `true`, `a` is assumed to be less than `b`.

## Example

```lua
local t = { 3, 1, 2 }
PrintTable(SortedDesc(t))
-- Prints 3, 2, 1
```

## See also
* [`Sorted()`](Sorted)