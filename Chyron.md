## What is it?
It's a label that has a message crawl across from right to left, like a stock ticker or the chyron on the lower quarter of a news show which shows the headlines on repeat.

## How do I use it?
Check out the [API Docs](https://demonnic.github.io/mdk/current/classes/Chyron.html) but here's an example:

```lua
local ch = require("MDK-1.chyron")
myCH = myCH or ch:new({
  height = 25, 
  name = "testch", 
  text = "This is a test of the emergency broadcast system. This is only a test.", 
  fontSize = "12"
})
```
Which looks like this:

[[https://demonnic.github.io/mdk/images/chyrondemo.gif]]