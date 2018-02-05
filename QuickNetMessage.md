```lua
QuickNetMessage(networkString: string, receiver: Player(serverside only), data: any...)
```

Shortcut for:
```lua
net.Start(networkString)
    net.Write(...)
net.Send(ToServer)()
```

## Arguments
* `networkString: string` - the network string to use.
* `receiver: Player(serverside only)` - the receiver of the message.
* `data: any...` - data to transfer.

## Example
```lua
net.Start('SendAge')
    net.WriteInt(3, 3)
    net.WriteBool(true)
net.SendToServer()
```
can be replaced with
```lua
QuickNetMessage('SendAge', 3, true)
```