## Just show it to me already

Use the following code to make a simple Chyron

```lua
local ch = require("MDK.chyron")
myCH = myCH or ch:new({
  height = 25, 
  name = "testch", 
  text = "This is a test of the emergency broadcast system. This is only a test.", 
  fontSize = "12"
})
```

Which looks like this: \
[[https://demonnic.github.io/mdk/images/chyrondemo.gif]]
