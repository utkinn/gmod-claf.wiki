```lua
DropRightWhile<T>(source: {T}, predicate: function[T -> bool]) -> {T}
```

Returns a copy of table excluding elements dropped from the end. Elements are dropped until predicate returns a falsy value.

## Example

```lua
PrintTable(DropRightWhile({ 1, 2, 3, 4, 5, 5 }, function(x) return x % 2 == 1 end))
-- Prints 1, 2, 3, 4
```

## See also
* [`Drop()`](Drop)
* [`DropWhile()`](DropWhile)
* [`DropRight()`](DropRight)