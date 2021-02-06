# Just show me the thing
These work largely the same as fText. For more examples of formatting text, please see [fText examples](https://github.com/demonnic/fText/wiki/fText-Examples). Really the only difference in how this formats text versus fText() is that TextFormatter remembers its formatting options.

Create a basic formatter and have it format a string
```lua
myFormatter = demonnic.TextFormatter:new( {
  width = 40, 
  cap = "[CAP]",
  capColor = "<orange>",
  textColor = "<light_blue>"
})
myMessage = "This is a test of the emergency broadcasting system. This is only a test"
cecho(myFormatter:format(myMessage))
```
[[images/textFormatter1.png]]

And if we want to change the capColor to green
```lua
myFormatter:setCapColor("<green>")
cecho(myFormatter:format(myMessage))
```
[[images/textFormatter2.png]]

Let's make the cap a bit different
```lua
myFormatter:setCap("<<")
cecho(myFormatter:format(myMessage))
```
[[images/textFormatter3.png]]

As you can see, changing the cap to something smaller changes the wrapping significantly.
Hmm, that's not what I wanted though. Let's turn mirroring on
```lua
myFormatter:setMirror(true)
cecho(myFormatter:format(myMessage))
```
[[images/textFormatter4.png]]

That's better! For more information on the TextFormatter, please see [TextFormatter](https://github.com/demonnic/fText/wiki/TextFormatter) and [fText](https://github.com/demonnic/fText/wiki/fText)