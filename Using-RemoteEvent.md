# RemoteEvent

**RemoteEvent are used to create event that can be called from server/client side to server/client side.**

> In exemple with use RemoteEvent to get information from the client side at ([Get or Execute Server from ClientSide](https://github.com/DKFN/ogk_gg/wiki/Get-or-Execute-Server-from-ClientSide))

 ⚠ You cannot call an RemoteEvent from the same side as you create (use CustomEvent) ⚠

## ClientSide RemoteEvent

When a RemoteEvent are created on the client side you just can call it from the server side using "CallRemoteEvent" and your first argument have to be the playerid.

``CLIENTSIDE: client/test.lua``
```lua
AddRemoteEvent("WelcomeToServer", function()
  local weapon = GetPlayerWeapon()	
  AddPlayerChat('test' ... weapon) -- test <weapon id> test
end)
```

``SERVERSIDE: server/test.lua``
```lua
CallRemoteEvent(player, "WelcomeToServer")
```

As well, if you want to get the player by another way then (GetPlayerId()) from the client side you can pass every argument you want.

``CLIENTSIDE: client/test.lua``
```lua
AddRemoteEvent("WelcomeToServer", function(player, action)
  local weapon = GetPlayerWeapon()	
  AddPlayerChat(player, 'test' ... weapon ... action) -- test <weapon id> test [send to the argument player not local]
end)
```

``SERVERSIDE: server/test.lua``
```lua
CallRemoteEvent(player, "WelcomeToServer", player, "test")
```
