```lua
TakeWhile<T>(source: {T}, n: int) -> {T}
```

Creates a slice of array with elements taken from the beginning. Elements are taken until `predicate` returns a falsy value.

## Example

```lua
PrintTable(TakeWhile({ 1, 1, 1, 2, 2, 1 }, function(x) return x == 1 end))
-- Prints 1, 1, 1, 2, 2
```

## See also
* [`Take()`](Take)
* [`TakeRightWhile()`](TakeRightWhile)