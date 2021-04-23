## So how does this work?

It adds a few constraints to Geyser.Gauge and runs a timer to check some variables and update the gauge accordingly.
It provides a way to update the text using a simple template

* Uses a simple token replacement system
  * `|c` is replaced by the current value
  * `|m` is replaced by the maximum value
  * `|p` is replaced by the percentage full (current/maximum)

And it can look up values from variables automatically. If your current health is stored in the currentHealth variable, then you would use "currentHealth"
Likewise, if it's within a table such as demonnic.vitals.currentHealth, then you would use "demonnic.vitals.currentHealth".

## Enough navel gazing and contemplating the universe, show me the code

```lua
-- the following will watch "gmcp.Char.Vitals.hp" and "gmcp.Char.Vitals.maxhp"
-- and update itself every 250 milliseconds
local SUG = require("MDK.sug")
myGauge = SUG:new({
  name = "myGauge",
  height = 50,
  width = 200, -- everything up to here is standard Geyser.Gauge
  updateTime = 250, -- this timer will update every 250ms, or 4 times a second
  textTemplate = "HP: |c/|m (|p%)", -- gauge will show "HP: 500/1000 (50%)" as the text if you had 500 current and 1000 max hp
  currentVariable = "gmcp.Char.Vitals.hp", --if gmcp.Char.Vitals.hp is nil or unreachable, it will use the defaultCurrent of 50
  maxVariable = "gmcp.Char.Vitals.maxhp",  --if gmcp.Char.Vitals.maxhp is nil or unreachable, it will use the defaultMax of 100
})
```
