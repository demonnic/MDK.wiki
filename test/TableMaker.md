# Concept
Formatting text into nice looking tables is something that comes up fairly frequently in text based gaming. And since I've created reusable formatting objects, I decided to leverage them to make a TableMaker object. You create the table, then add the columns of information you want to it. Each column is a formatter which will be used to format the text in that column. In addition to the usual TextFormatter options, they also have an options name field, which can be used to optionally print the table headings. You then add rows to it, and each row is a table of the strings you want formatted and placed in the table. 

See [here](https://github.com/demonnic/fText/wiki/TableMaker-examples) for example snippets.
<br>
See [here](https://demonnic.github.io/fText/modules/demonnic.TableMaker.html) for the API Docs

# Usage
## demonnic.TableMaker:new(options)
options is a table which contains options for the overall table itself. Where color defaults are mentioned, I use the color name version as it defaults to cecho() formatting, but appropriate defaults for white in the d and h formats are used when those are selected. The valid options for inclusion in this table are:

* formatType
  * what type of echo are you going to feed this through? Defaults to 'c' for cecho. Can be 'd' for decho or 'h' for hecho. Set to anything else if you want an uncolored table for use with regular echo.
* printHeaders
  * should we add an extra row at the top which contains the names of each column? Useful for identifying the information contained in the table.  
* headCharacter
  * The character used to construct the very top of the table. A solid line of these characters is used, defaults to `*`
* footCharacter
  * The character used to construct the very bottom of the table. A solid line of these characters is used. defaults to `*`
* edgeCharacter
  * the character used to form the left and right edges of the table. There is one on either side of every line. Defaults to `*`
* frameColor
  * The color to use for the frame. The frame is the border around the outside edge of the table (headCharacter, footCharacter, and edgeCharacters will all be this color). Defaults to `<white>`
* rowSeparator
  * the character used to form the lines between rows of text. Defaults to `-`
* separator
  * the character used in between columns. Defaults to `|`
* separatorColor
  * the color used for the separators, the things which divide the rows and columns internally. (separator and rowSeparator will be this color) Defaults to being the same as frameColor if not explicitly set.
* autoEcho
  * when set to true will echo the table automatically to the console set via autoEchoConsole, or the main window if autoEchoConsole is not set. Still returns the formatted table (unless allowPopups is set, see below)
* autoEchoConsole
  * MiniConsole to autoEcho to. If this is not set it will autoEcho to the main console.
* autoClear
  * If you have autoEcho set and you are echoing to a miniconsole (have autoEchoConsole set to anything but "main") then setting this to true will automatically clear the console before echoing to it.
* allowPopups
  * setting this to true allows you to make cells in the table clickable, as well as give them right-click menus. please see [ClickableTables](https://github.com/demonnic/fText/wiki/ClickableTables)

## demonnic.TableMaker:addColumn(options, position)
* options is the table of options to be passed to demonnic.TextFormatted:new(). Please see TextFormatter for valid options. There is also an additional `name` option, which is used if printHeaders is true. 
* position is optional, and if provided will insert the column at the specified position. If not specified, column will be placed at the end.

## demonnic.TableMaker:addRow(rowInformation, position)
* rowInformation is an indexed table containing the strings to be formatted for the table. an example for a 3 column table might be `{ "healing", "bloodvial12583", "40" }` Entries can also be functions, so long as the function returns a string.
* position is optional, and if provided will insert the row at the specified position in the table. If not specified, row will be placed at the end.

## demonnic.TableMaker:deleteRow(position)
* position is the row you want to delete. 

## demonnic.TableMaker:deleteColumn(position)
* position is the column you want to delete.

## demonnic.TableMaker:setCell(row, column, entry)
* row is the row number for the cell you want to change
* column is the column number for the cell you want to change
* entry is what you want to put in the cell. Can be a string, or a function that returns a string. 

## demonnic.TableMaker:replaceColumn(options, position)
Like addColumn, but position is no longer optional and will determine what column is replaced by this one

## demonnic.TableMAker:replaceRow(rowInformation, position)
like addRow, but position is no longer optional and will determine what row is replace by this one

## demonnic.TableMaker:assemble()
This returns the table, all formatted and colorized, as a string suitable for running through the echo of your choice (see formatType option above)
