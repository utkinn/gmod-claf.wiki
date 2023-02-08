```lua
DropWhile<T>(source: {T}, predicate: function[T -> bool]) -> {T}
```

Returns a copy of table excluding elements dropped from the beginning. Elements are dropped until predicate returns a falsy value.

## Example

```lua
PrintTable(DropWhile({ 1, 1, 2, 3, 4, 5 }, function(x) return x % 2 == 1 end))
-- Prints 2, 3, 4, 5
```

## See also
* [`Drop()`](Drop)
* [`DropRight()`](DropRight)
* [`DropRightWhile()`](DropRightWhile)