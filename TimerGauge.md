## What is it?

TimerGauge is an animated cooldown timer of sorts. It is born of the work I did on [anitimers](https://github.com/demonnic/animatedtimers) and largely follows the same format, but this time I've written it as an extension to Geyser.Gauge.
For more information on Geyser gauges, please see
* the Geyser.Gauge manual on the [Mudlet wiki](https://wiki.mudlet.org/w/Manual:Geyser#Geyser.Gauge) 
* the [API docs](https://www.mudlet.org/geyser/files/geyser/GeyserGauge.html)

## How do I use it?

Here is an example that will work with the MDK example package included with each release.

```lua
local TimerGauge = require("MDKExample-1.timergauge")
local baseCss = [[
  border-width: 4px;
  border-radius: 7;
]]
local myCss1 = baseCss .. [[
  border-color: red;
  background-color: green;
]]
local myCss2 = baseCss .. [[
  border-color: green;
  background-color: red;
]]
testGauge = TimerGauge:new({
  name = "testTimerGauge",
  x = 100,
  y = 100,
  height = 40,
  width = 200,
  time = 10,
  showTimer = true,
  timerCaption = "Test1",
  cssFront = myCss2,
  cssBack = myCss1,
  cssText = baseCss,
  active = true,
  autoHide = false,
  hook = function() echo("\nThis is testGauge's hook!\n") end,
})
```
Which produces the following timergauge (the animated gif makes it look jerkier than it is in practice):

[[https://demonnic.github.io/gifs/timergauge.gif]]

## Ok, but what's all that mean?

Like with other Geyser style UI objects, the :new call for a TimerGauge takes a table of options (which control the size, location, and behaviour of the object), and the parent which should hold the new object. In addition to all the usual properties and functions you get from Geyser.Gauge you also have the following new options for TimerGauge

```lua
{
  time = 10,               -- how long should the timer run for? No default, must be provided, cannot be 0

  timerCaption = "Test 1", -- Text added to the timergauge after the time, if shown. defaults to ""

  showTime = true,         -- should the time left be shown on the gauge? Defaults to true

  cssFront = "",           -- the stylesheet to use for the fill portion of the gauge. 
                           -- not set by default

  cssBack = "",            -- the stylesheet to use for the empty portion of the gauge. 
                           -- If cssFront is set but not cssBack, cssBack will use the same as cssFront but with 
                           -- a background color of black. 
                           -- Otherwise defaults to not set

  cssText = "",            -- the stylesheet to use for the text portion of the gauge. 
                           -- Not usually needed, defaults to unset

  hook = [[return true]],  -- code to execute when the timer runs out. 
                           -- Will accept code as a string or a function, the same as tempTimer does.
                           -- is not set by default

  autoHide = true,         -- should the timer hide itself when it runs out or when you stop it? 
                           -- Defaults to true

  autoShow = true,         -- should the timer show itself automatically when started/restarted? 
                           -- Defaults to true

  active = true,           -- should the timer start running right away? Defaults to true. 
                           -- Can also be queried to see if it is running.

  updateTime = "10",       -- the number of milliseconds to wait between updating the gauge fill and text. 
                           -- Defaults to 10 
}
```

The full API documentation for your version of the MDK is included in the docs folder in the MDK release zip.