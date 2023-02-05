```lua
Reduce<T>(source: {T}, reducer: function[T, T -> T], initial?: T) -> T
```

Executes the `reducer` callback function on each element of the table, in order, passing in the return value from the calculation on the preceding element. The final result of running the reducer across all elements of the array is a single value.

If `initial` is provided, it will be used as the initial value of the accumulator.
Otherwise `initial` is assumed to be `source[1]`.

If `source` is empty and `initial` is `nil` or not specified, returns `nil`.

## Example

```lua
local nums = { 1, 2, 3 }
local sum = Reduce(nums, function(prev, curr) return prev + curr end)
assert(sum == 6)
```

## See also
* [`Sum()`](Sum)