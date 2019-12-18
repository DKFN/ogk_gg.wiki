Currently in onset we can use **HTML & CSS and js** file to make some visual ui content like **HUD or Scoreboard** and also more complexe ui like **Shops and inventory.**

## Adding asset
You need first to add your asset in your package.json :+1: 

```json
 "files": [
        "gui/js/test.js",
        "gui/images/test.png",
        "gui/test.html"
    ]
```

Also you need to start all of your file declaration with 
```html
http://asset/<package name>/gui

Ex (test.html):
<link rel="stylesheet" href="http://asset/test/gui/test.css" />

```

## Creating UI 
To start working with UI you have to setup your UI :
```lua
local hud -- this is the local variable, can be used in other clientside function & file.

hud = CreateWebUI(0.0, 0.0, 0.0, 0.0, 5, 10) -- This function create the ui
LoadWebFile(hud, "http://asset/ogk_gg/gui/ui.html") -- load your web asset
SetWebAlignment(hud, 0.0, 0.0)
SetWebAnchors(hud, 0.0, 0.0, 1.0, 1.0)
SetWebVisibility(hud, WEB_VISIBLE|)
```

## Functions:

### CreateWebUI
```lua
CreateWebUI(x, y, width, height [, zOrder, frameRate])
```


### Displaying UI
```lua
SetWebVisibility(UI_name, WEB_VISIBLE|WEB_HIDDEN)
```

### Set use input mode 
```lua
SetInputMode(INPUT_GAME|INPUT_GAMEANDUI|INPUT_UI)
```

### ExecuteJS
```lua
ExecuteWebJS(UI_name, "Exemple('" .. string .. "'," .. int ..  ")")
```
_Don't forget to add '' for string paramaters_

### Execute lua event 

_In your html <head>:_
```html
<script>
	(function (obj) {
		ue.game1 = {};
		ue.game.callevent = function (name, ...args) {
			if (typeof name != "string") {
				return;
			}

			if (args.length == 0) {
				obj.callevent(name, "")
			}
			else {
				let params = []
				for (let i = 0; i < args.length; i++) {
					params[i] = args[i];
				}
				obj.callevent(name, JSON.stringify(params));
			}
		};
	})(ue.game);
	CallEvent = ue.game.callevent;
</script>
```

_In your js file_
```js
CallEvent("EventName", args)
```

_In your clientside lua package file_:
```lua
AddEvent("EventName", function()
AddPlayerChat('salut')
end)
```
⚠️ **WebUI features are only in ClientSide see "Get serverdata clientside" to get data server from clientside** ⚠️