```lua
Drop<T>(source: {T}, n: int) -> {T}
```

Returns a copy of table with `n` elements removed from the beginning. Returns an empty table if `n > #source`.

## Example

```lua
PrintTable(Drop({ 1, 2, 3, 4, 5 }, 3))
-- Prints 4, 5
```

## See also
* [`DropWhile()`](DropWhile)
* [`DropRight()`](DropRight)
* [`DropRightWhile()`](DropRightWhile)