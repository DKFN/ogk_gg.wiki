## Execute or getting server data from clientside 
_To get Server data like variables or execute some Server function you need to create a **RemoteEvent**_

### ServerSide
```lua
function GetScoreBoardData(player) 
	local serverName = GetServerName()
	local PlayerTable = { }

	for k, v in ipairs(GetAllPlayers()) do
		PlayerTable[k] = {
			GetPlayerName(v),
			players[v].weapon,
			players[v].kills,
			players[v].deaths
		}
	end
	CallRemoteEvent(player, "SetScoreBoardData", serverName, PlayerTable)
end
AddRemoteEvent("GetScoreBoardData", GetScoreBoardData)
```

### ClientSide
_Execute this fonction everyhere in your client file when you want to update your ui information or making action._
```lua
CallRemoteEvent("GetScoreBoardData")
```

_Always in your client file this is the event when you can work with your server returned data_
```lua
-- Server Sent Events
function SetScoreBoardData(servername, players) 
	ExecuteWebJS(scoreboard, "ServerVersion('"..servername.."')")
	ExecuteWebJS(scoreboard, "RemovePlayers()")

	-- table.sort(players, function(ply1, ply2)
	-- 	return ply1.kills > ply2.kills
	-- end)

	for k, v in pairs(players) do
		ExecuteWebJS(scoreboard, "AddPlayer('"..v[1].."', "..v[2]..", "..v[3]..", "..v[4]..")")
	end
end
AddRemoteEvent("SetScoreBoardData", SetScoreBoardData)
```