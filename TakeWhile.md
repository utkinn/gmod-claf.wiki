```lua
TakeWhile<T>(source: {T}, predicate: function[T -> bool]) -> {T}
```

Returns a copy of table with elements taken from the beginning. Elements are taken until `predicate` returns a falsy value.

## Example

```lua
PrintTable(TakeWhile({ 1, 1, 1, 2, 2, 1 }, function(x) return x == 1 end))
-- Prints 1, 1, 1
```

## See also
* [`Take()`](Take)
* [`TakeRight()`](TakeRight)
* [`TakeRightWhile()`](TakeRightWhile)