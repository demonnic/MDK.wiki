# Now with 100% less amnesia!
The TextFormatter provides a reusable and adjustable way to format your text. It's like a demonnic:fText() you can take with you. It also provides a bit more type checking for some things. The other major difference is it defaults to formatType = `c` rather than uncolored, as I've found this to be the more common use case. The uncolored default was kept for cfText/align largely for historical reasons.

All of a TextFormatter's options can be adjusted/viewed via the options table. So if you make the formatter like `testFormatter = demonnic.TextFormatter:new()` then you can set and access the options table via `testFormatter.options`; however, where possible it is recommended that you use the set functions below, as they provide more error handling and type checking. If you really know what you're doing and just want to change an option without the overhead of type checking and the like though, `testFormatter.option.wrap = true` would set the formatter's wrap option to true, etc.

## demonnic.TextFormatter:new(options)
options is a table of formatting options. Please see [fText](https://github.com/demonnic/fText/wiki/fText) for a full list of options available for formatting. formatType defaults to `c` rather than `""`

## demonnic.TextFormatter:format()
Returns a string, formatted according to the formatter options being held by the TextFormatter

## the following methods are all for setting the corresponding formatter option of the TextFormatter
* demonnic.TextFormatter:setMirror(mirror)
* demonnic.TextFormatter:setInside(inside)
* demonnic.TextFormatter:setAlignment(alignment)
* demonnic.TextFormatter:setSpacer(spacer)
* demonnic.TextFormatter:setTextColor(textColor)
* demonnic.TextFormatter:setSpacerColor(spacerColor)
* demonnic.TextFormatter:setCapColor(capColor)
* demonnic.TextFormatter:setCap(cap)
* demonnic.TextFormatter:setWidth(width)
* demonnic.TextFormatter:setWrap(wrap)