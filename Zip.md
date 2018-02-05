```lua
Zip(tables...) -> table-of-tables
```

Creates and returns a zipped table.

Imagine like the supplied tables are put vertically side-by-side and each row is put to a separate table, then that rows' tables are put together in a container table:
```lua
local a = {0, 1, 2, 3}
local b = {4, 5, 6, 7}
local c = {8, 9, 10, 11}

result = Zip(a, b, c)

--[[
a | b | c
---------
0 | 4 | 8       ->-->-->-
|   |   |             /
|   |   |           /
|   |   |         /
1 | 5 | 9       ->-->-->-
|   |   |             /
|   |   |           /
|   |   |         /
2 | 6 | 10      ->-->-->-
|   |   |             /
|   |   |           /
|   |   |         /
3 | 7 | 11      ->-->-->-
]]

--[[result:
{
    {0, 4, 8},
    {1, 5, 9},
    {2, 6, 10},
    {3, 7, 11}
}
    
]]
```