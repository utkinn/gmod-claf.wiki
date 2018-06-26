```lua
net.QuickMsg(networkString: string, receiver: Player(serverside only), any...)
```

Shortcut for:
```lua
net.Start(networkString)
    net.Write(...)
net.Send(ToServer)()
```

> **Warning:** You should use `net.Read()` instead of typed reading functions (`net.ReadBool()`, `net.ReadString()`, etc.) in the corresponding `net.Receive()`, as `net.QuickMsg()` uses [`net.WriteType()`](http://wiki.garrysmod.com/page/net/WriteType) for writing data.

## Arguments
* `networkString: string` - the network string to use.
* `receiver: Player(serverside only)` - the receiver of the message.
* `any...` - data to transfer.

## Example
```lua
net.Start('SendAge')
    net.WriteInt(3, 3)
    net.WriteBool(true)
net.SendToServer()
```
can be replaced with

```lua
net.QuickMsg('SendAge', 3, true)
```
