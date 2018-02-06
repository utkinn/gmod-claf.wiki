```lua
Flags(flagNames: {string}) -> flagset
```

Creates and returns a flag set from `flagNames`.  
Flags can be batched with [`bit.bor()` *(standard)*](http://wiki.garrysmod.com/page/bit/bor) and read with [`bit.band()` *(standard)*](http://wiki.garrysmod.com/page/bit/band).

## Arguments
* `flagNames: {string}` - list of flag names.

## Example
```lua
Settings = Flags('SHOW_WELCOME', 'SHOW_HELP', 'SHOW_HINTS')

-- Combining flags
userSettings = bit.bor(Settings.SHOW_WELCOME, Settings.SHOW_HELP)

-- Reading flags
welcome = bit.band(userSettings, Settings.SHOW_WELCOME) -- true
help = bit.band(userSettings, Settings.SHOW_HELP)    -- true
hints = bit.band(userSettings, Settings.SHOW_HINTS) -- false
```

## See also
* [`Enum()`](Enum) - prefer this if you aren't going to batch flags.