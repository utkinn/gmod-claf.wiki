```lua
TakeRightWhile<T>(source: {T}, predicate: function[T -> bool]) -> {T}
```

Creates a copy of table with elements taken from the end. Elements are taken until `predicate` returns a falsy value.

## Example

```lua
PrintTable(TakeRightWhile({ 1, 3, 2, 2, 1, 1 }, function(x) return x == 1 end))
-- Prints 1, 1
```

## See also
* [`Take()`](Take)
* [`TakeWhile()`](TakeWhile)
* [`TakeRight()`](TakeRight)