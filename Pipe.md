```lua
Pipe(source: {any}) -> PipeObj
```

`Pipe` lets you write more concise functional code when dealing with multiple table transformations.

So, instead of poorly readable code like this:

```lua
local areas = navmesh.Find(startPos, math.huge, 16384, 16384)
local hidingSpots = Map(
    Filter(Flatten(Map(areas, function (area) return area:GetHidingSpots() end)), isLocationBigEnoughToHideAt), 
    function (hideyLocation)
        return {
            pos = hideyLocation,
            occupant = nil
        }
    end
)
```

you can write:

```lua
local areas = navmesh.Find(startPos, math.huge, 16384, 16384)
local hidingSpots = Pipe(areas)
    :Map(function(area) return area:GetHidingSpots() end)
    :Flatten()
    :Filter(isLocationBigEnoughToHideAt)
    :Map(function(hideyLocation)
        return {
            pos = hideyLocation,
            occupant = nil
        }
    )
    :ToTable()
```

## Arguments
* `source: {any}` - table to perform transformations with.

## Returns
* `PipeObj` - object with methods that perform transformations.

## Transformations
Methods listed below return `PipeObj`, allowing to chain multiple transformations.
They mostly replicate their global counterparts.
See the [Functions page](functions) for their documentation.

- `Map(editor: function[any -> any])`
- `Filter(predicate: function[any -> bool])`
- `FilterKeyed(predicate: function[any -> bool])`
- `Flatten()`
- `Reverse()`

## Terminators
Methods listed below terminate the pipe.
They mostly replicate their global counterparts.
See the [Functions page](functions) for their documentation.

- `ToTable()`
- `Any()`
- `All()`
- `None()`
- `Count(predicate: function[any -> bool])`
- `One()`
- `Few()`
- `Min()`
- `Max()`
- `Sum()`