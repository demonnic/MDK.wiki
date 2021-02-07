## Let's format some text y'all

All the code below assumes you've run the following (or equivalent) in the same script.

```lua
local ftext = require("MDK.ftext")
```

Centered, mirrored caps, spacer inside

```lua
cecho(ftext.fText("some text", {alignment = "center", width = 30, cap = "{[[", spacer = "=", inside = true, mirror = true}))
```

[[images/fText1.png]]

Centered, mirror caps, spacer outside

```lua
cecho(ftext.fText("some text", {alignment = "center", width = 30, cap ="{[[", spacer = "=", inside = false, mirror = true})
```

[[images/fText2.png]]

Centered, no mirroring, spacer inside

```lua
cecho(ftext.fText("some text", {alignment = "center", width = 30, cap = "[Bal]", spacer = "=", inside = true, mirror = false}))
```

[[images/fText3.png]]

Centered, no mirroring, spacer outside

```lua
cecho(ftext.fText("some text", {alignment = "center", width = 30, cap = "[Bal]", spacer = "=", inside = false, mirror = false}))
```

[[images/fText4.png]]

Left Aligned, spacer inside, `<green>` capColor, `<purple>` spacerColor, `<red>` textColor

```lua
cecho(ftext.fText("some text", {alignment = "left", width = 30, cap = "|", spacer = ".", inside = true, capColor = "<green>", spacerColor = "<purple>", textColor = "<red>", formatType = 'c'}))
--or alternately
cecho(ftext.cfText("some text", {alignment = "left", width = 30, cap = "|", spacer = ".", inside = true, capColor = "<green>", spacerColor = "<purple>", textColor = "<red>"}))
```

[[images/fText5.png]]

Right Aligned, spacer inside, `<green>` capColor, `<purple>` spacerColor, `<red>` textColor

```lua
cecho(ftext.fText("some text", {alignment = "right", width = 30, cap = "|", spacer = ".", inside = true, capColor = "<green>", spacerColor = "<purple>", textColor = "<red>", formatType = 'c'}))
--or alternately
cecho(ftext.fText("some text", {alignment = "right", width = 30, cap = "|", spacer = ".", inside = true, capColor = "<green>", spacerColor = "<purple>", textColor = "<red>"}))
```

[[images/fText6.png]]

For more information, please see [[fText]]
