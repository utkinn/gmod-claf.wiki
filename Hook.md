```lua
Hook(event: string, callback: function, ID: any(optional)) -> ID: string
```

Wrapper for standard [`hook.Add`](http://wiki.garrysmod.com/page/hook/Add).

**Arguments**
* `event: string` - the event name.
* `callback: function` - the event callback. This function is executed when it happens.
* `ID: any(optional)` - the hook ID. Can be used for replacing or removing this hook. If ID isn't specified, it will be generated automatically and returned.

**Returns**
* `ID: string` - the hook ID. Can be used for controlling hooks with automatically generated names.
