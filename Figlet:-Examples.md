# Or how to actually use this

The examples here are pretty basic. For a more extensive idea of what you could do with it, check out <https://github.com/demonnic/figinator>

These all assume you've installed the MDK package, required figlet, and loaded the included font like so:

```lua
local fig = require("MDK.figlet")
fig.readfont(getMudletHomeDir() .. "/MDK/Big.flf")
```

## Basic text

```lua
echo(fig.getString("Test"))
```

```txt
 _______                _    
|__   __|              | |   
   | |      ___   ___  | |_  
   | |     / _ \ / __| | __| 
   | |    |  __/ \__ \ | |_  
   |_|     \___| |___/  \__| 
```

## With kerning

```lua
-- echo(fig.getString("Test", true))
echo(fig.getKern("Test"))
```

```txt
 _______             _   
|__   __|           | |  
   | |     ___  ___ | |_ 
   | |    / _ \/ __|| __|
   | |   |  __/\__ \| |_ 
   |_|    \___||___/ \__|
                         
```

## With smushing

```lua
-- echo(fig.getString("Test", nil, true))
echo(fig.getSmush("Test"))
```

```txt
 _______          _   
|__   __|        | |  
   | |    ___ ___| |_ 
   | |   / _ / __| __|
   | |  |  __\__ | |_ 
   |_|   \___|___/\__|
                      
```
