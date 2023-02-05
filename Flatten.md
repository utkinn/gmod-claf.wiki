```lua
Flatten(tableOfTables: table) -> table
```

Given a table of tables, returns a new table with all the elements of the provided tables.

## Example

```lua
local numbers = { { 1, 2, 3 }, { 4, 5, 6 } }
local flatNumbers = Flatten(numbers)

assert(table.concat(flatNumbers) == table.concat({ 1, 2, 3, 4, 5, 6 })
```