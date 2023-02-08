```lua
TakeRight<T>(source: {T}, n: int) -> {T}
```

Returns a copy of table with `n` elements taken from the end. Returns a copy of the source table if `n > #source`.

## Example

```lua
PrintTable(Take({ 1, 2, 3, 4, 5 }, 3))
-- Prints 3, 4, 5
```

## See also
* [`Take()`](Take)
* [`TakeWhile()`](TakeWhile)
* [`TakeRightWhile()`](TakeRightWhile)