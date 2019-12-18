To avoid nude players you need to write Server and a Client side :fire: 

### Serverside
```lua
local defaultCloth = 1
function OnPlayerSpawn(playerid)
   -- Avoids nude players
   for _, v in ipairs(GetAllPlayers()) do
       local assigned_cloth -- Production bug found during playtest
       if (players[v]) then
           assigned_cloth = players[v].cloth
       else
           assigned_cloth = defaultCloth
       end

       CallRemoteEvent(playerid, "setClothe", assigned_cloth) -- set la tenu des joueurs pour le joueur
       CallRemoteEvent(v, "setClothe", playerid, players[playerid].cloth) -- set la tenue du joueur pour les autres joueurs
   end
end
AddEvent("OnPlayerSpawn", OnPlayerSpawn) -- spawn and respawn handle the player die and downgrade 
``` 

### Clientside
```lua
function setClothe(player, clothId)
	SetPlayerClothingPreset(player, clothId)
end
AddRemoteEvent("setClothe", setClothe) 
```