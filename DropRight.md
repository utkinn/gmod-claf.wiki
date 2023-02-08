```lua
DropRight<T>(source: {T}, n: int) -> {T}
```

Returns a copy of table with `n` elements removed from the end. Returns an empty table if `n > #source`.

## Example

```lua
PrintTable(DropRight({ 1, 2, 3, 4, 5 }, 3))
-- Prints 1, 2
```

## See also
* [`Drop()`](Drop)
* [`DropWhile()`](DropWhile)
* [`DropRightWhile()`](DropRightWhile)