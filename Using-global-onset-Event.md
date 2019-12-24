## Introduction

When you want to make ressources on Onset, you have to work with "Event".

Global onset event are called using "**AddEvent**", you can link a function to the event.

``AddEvent("EventName", function_name)``

**Ex:**
```lua
function test()

end
AddEvent("EventName", test)
```

## Client & Server
Onset are divided in two Client and server, in fact all event have an category (Client or Server or maybe Client and Server)

![](https://i.imgur.com/ZNP7V9l.png)

**In exemple:**
### OnPlayerJoin
![](https://i.imgur.com/9h02z3h.png)

_Only Restricted to server side_

### GetPlayerName
![](https://i.imgur.com/Qzj7OCe.png)

_Avaible on Client and Server side_