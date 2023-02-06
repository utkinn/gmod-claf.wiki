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

## Available methods
`Pipe` supports any function that:
1. Is available globally
2. Accepts a table as its first argument
3. Optionally accepts additional arguments
4. Returns some kind of a result.
   - If a table is returned, it will be wrapped in a `PipeObj` allowing continue the transformation chain.
   - If something else other than a table is returned, it will be used as the entire `Pipe` chain's result.

Most of CLAF's ["Functional programming" functions](Functions) match these criteria. You can also make your own functions for using them with `Pipe`, as long as they match all requirements.

Additionaly, `PipeObj` has a `ToTable` method that returns the resulting table after all transformations.