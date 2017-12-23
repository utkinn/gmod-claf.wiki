```lua
Flags(flagNames: {string}) -> {number}
```

Creates a flag set.  
Flags can be batched with [`bit.band()` *(standard)*](http://wiki.garrysmod.com/page/bit/band).

## Arguments
* `flagNames: {string}` - list of flag names.

## Returns
* `{number}` - the created flag set.

## See also
* [`Enum()`](Enum) - prefer this if you aren't going to batch flags.