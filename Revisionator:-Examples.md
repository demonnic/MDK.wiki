## Just show me how it works already

Ok, ok. We'll use a basic EMCO example. Imagine you are creating a very basic EMCO for your package:

```lua
local emco = require("MDK.emco")
myEMCO = emco:new({
  name = "my EMCO",
  consoles = {
    "All",
    "OOC",
    "Tells",
    "Local",
    "Newbie"
  },
  allTab = true,
  allTabName = "All",
})
local function loader(eventName, packageName)
  if eventName == "sysLoadEvent" or packageName == "The Name of Your Package" then
    myEMCO:load()
  end
end

local function saver(eventName, packageName)
  if eventName == "sysExitEvent" or packageName == "The Name of Your Package" then
    myEMCO:save()
  end
end
registerNamedEventHandler("The Name of Your Package", "load", "sysLoadEvent", loader)
registerNamedEventHandler("The Name of Your Package", "install", "sysInstall", loader)
registerNamedEventHandler("The Name of Your Package", "exit", "sysExitEvent", saver)
registerNamedEventHandler("The Name of Your Package", "uninstall", "sysUninstall", saver)
```

And after you release a version or two, you decide to add some basic tab styling. You're using myEMCO:save() to save the settings on profile close/package uninstall, and myEMCO:load() on profile load and package install, so you're nicely preserving your user's changes too. But even if they haven't changed anything, they won't get the nice new tab styling. Only fresh installs will. So say your new EMCO code looks like this:

```lua
local emco = require("MDK.emco")
local baseStyle = Geyser.StyleSheet:new(f [[
  border-width: 2px; 
  border-style: solid; 
]])
local activeStyle = Geyser.StyleSheet:new(f [[
  border-color: green;
  background-color: black;
]], baseStyle)
local inactiveStyle = Geyser.StyleSheet:new(f [[
  border-color: black;
  background-color: black;
]], baseStyle)
myEMCO = emco:new({
  name = "my EMCO",
  consoles = {
    "All",
    "OOC",
    "Tells",
    "Local",
    "Newbie"
  },
  allTab = true,
  allTabName = "All",
  activeTabCSS = activeStyle:getCSS(),
  inactiveTabCSS = inactiveStyle:getCSS(),
})
```

That nice new styling gets lost on existing users when they update their package. With the revisionator, we can force the issue a bit. If you add the following code beneath where you make the EMCO above:

```lua
local rev = require("MDK.revisionator")
local emcoRev = rev:new({
  name = "myEMCORevisionator"
})
emcoRev:addPatch(function()
  myEMCO:setActiveTabCSS(activeStyle:getCSS())
  myEMCO:setInactiveTabCSS(inactiveStyle:getCSS())
end)

local function saver(eventName, packageName)
  if eventName == "sysExitEvent" or packageName == "The Name of Your Package" then
    myEMCO:save()
  end
end

local function loader(eventName, packageName)
  if eventName == "sysLoadEvent" or packageName == "The Name of Your Package" then
    myEMCO:load()
    -- new stuff below here
    local changed = emcoRev:migrate()
    if changed then -- save the emco changes back to its own save file
      myEMCO:save()
    end
  end
end
registerNamedEventHandler("The Name of Your Package", "load", "sysLoadEvent", loader)
registerNamedEventHandler("The Name of Your Package", "install", "sysInstall", loader)
registerNamedEventHandler("The Name of Your Package", "exit", "sysExitEvent", saver)
registerNamedEventHandler("The Name of Your Package", "uninstall", "sysUninstall", saver)
```

The first time they upgrade to this new version of the package, it will explicitly call the set functions for the tab changes and then save the config to disk. So any of the rest of their changes are kept, but they get the new tab styling you've added in since. Also importantly, this script is only run the first time `emcoRev:migrate()` is called. In future package upgrades, it won't rerun the patch because it will already have been applied. So if they change the stylesheets themselves after that it doesn't stomp on their changes.

The full script when put together might look like this:

```lua
local emco = require("MDK.emco")
local rev = require("MDK.revisionator")
local baseStyle = Geyser.StyleSheet:new(f [[
  border-width: 2px; 
  border-style: solid; 
]])
local activeStyle = Geyser.StyleSheet:new(f [[
  border-color: green;
  background-color: black;
]], baseStyle)
local inactiveStyle = Geyser.StyleSheet:new(f [[
  border-color: black;
  background-color: black;
]], baseStyle)
myEMCO = emco:new({
  name = "my EMCO",
  consoles = {
    "All",
    "OOC",
    "Tells",
    "Local",
    "Newbie"
  },
  allTab = true,
  allTabName = "All",
  activeTabCSS = activeStyle:getCSS(),
  inactiveTabCSS = inactiveStyle:getCSS(),
})

local emcoRev = rev:new({
  name = "myEMCORevisionator"
})
emcoRev:addPatch(function()
  myEMCO:setActiveTabCSS(activeStyle:getCSS())
  myEMCO:setInactiveTabCSS(inactiveStyle:getCSS())
end)

local function saver(eventName, packageName)
  if eventName == "sysExitEvent" or packageName == "The Name of Your Package" then
    myEMCO:save()
  end
end

local function loader(eventName, packageName)
  if eventName == "sysLoadEvent" or packageName == "The Name of Your Package" then
    myEMCO:load()
    -- new stuff below here
    local changed = emcoRev:migrate()
    if changed then -- save the emco changes back to its own save file
      myEMCO:save()
    end
  end
end
registerNamedEventHandler("The Name of Your Package", "load", "sysLoadEvent", loader)
registerNamedEventHandler("The Name of Your Package", "install", "sysInstall", loader)
registerNamedEventHandler("The Name of Your Package", "exit", "sysExitEvent", saver)
registerNamedEventHandler("The Name of Your Package", "uninstall", "sysUninstall", saver)
```
