## Or: How about we just show you how it works

### Create a basic starting table with default options

```lua
local TableMaker = require("MDK.ftext").TableMaker
testMaker = TableMaker:new()
-- Though by itself, it won't really do much. So let's add a few columns to it
testMaker:addColumn({name = "col1", width = 15, textColor = "<orange>"})
testMaker:addColumn({name = "col2", width = 20, textColor = "<green>"})
testMaker:addColumn({name = "col3", width = 30, textColor = "<purple>"})
-- These are fairly minimal format options, but are enough for our demonstration purposes. 
-- So now we've described the formatting for our table, let's add some information to display and print it out.
testMaker:addRow({"row 1 col 1", "row 1 col 2", "row 1 col 3"})
testMaker:addRow({"row 2 col 1", "row 2 col 2", "row 2 col 3"})
testMaker:addRow({"row 3 col 1", "row 3 col 2", "row 3 col 3"})
cecho(testMaker:assemble())
```

[[images/basic-tablemaker.png]]

Not bad for 8 lines of code, eh?

### Let's replace that first column with one a little less wide to show word wrap

```lua
testMaker:replaceColumn({name = "col1b", width = 10}, 1)
cecho(testMaker:assemble())
```

[[images/replaceColumn1.png]]

### Excellent! But those rows are all kind of samey looking, let's replace one

```lua
testMaker:replaceRow({"blah", "", "feh"},2)
cecho(testMaker:assemble())
```

[[images/replaceRow2.png]]

### Hmmm, let's see what it looks like without the column headers in place

```lua
testMaker.printHeaders = false
cecho(testMaker:assemble())
```

[[images/noHeaders.png]]

### Alright. Now what if we made the outer frame red?

```lua
testMaker.frameColor = "<red>"
cecho(testMaker:assemble())
```

[[images/redFrame.png]]

### And now the inner frame, let's make it blue

```lua
testMaker.separatorColor = "<blue>"
cecho(testMaker:assemble())
```

[[images/blueSep.png]]

### How about a new table which has a title and no row separators

```lua
local TableMaker = require("MDK.ftext").TableMaker

testMaker = TableMaker:new({
  title = "Test Table",
  printTitle = true,
  titleColor = "<red>",
  printHeaders = false,
  separateRows = false,
})
testMaker:addColumn({name = "col1", width = 15, textColor = "<orange>"})
testMaker:addColumn({name = "col2", width = 20, textColor = "<green>"})
testMaker:addColumn({name = "col3", width = 30, textColor = "<purple>"})
testMaker:addRow({"row 1 col 1", "row 1 col 2", "row 1 col 3"})
testMaker:addRow({"row 2 col 1", "row 2 col 2", "row 2 col 3"})
testMaker:addRow({"row 3 col 1", "row 3 col 2", "row 3 col 3"})
cecho(testMaker:assemble())
```

[[images/titledTable.png]]

I hope you're starting to see the kinds of things you can do with this, and how it may make formatting large amounts of items for display on your miniconsoles or main console a bit easier.
For further information on the options available, please see [[fText: TableMaker]]
