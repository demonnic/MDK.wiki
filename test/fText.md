# The start of it all
These are the basic building blocks of the fText library, and are used by the TextFormatter and TableMaker to do the actual work of formatting text into specific widths/alignments/etc. It's all built around the table of formatting options.

## Speaking of, what are my formatting options?
There is a common set of formatting options in use by the fText library. These are all entries which can be included in the table you pass in to fText() etc and each will have its own effect on the formatted output. 
* wrap
  * boolean value, defaults to true. This controls whether we will wordwrap items so they fit within the specified width. If false, it overruns its formatting if it's longer than the specified width (largely for backwards compatibility)
* formatType
  * Determines the color formatting in use by the formatter. There are many valid options depending on how you want the text formatted. Defaults to `""`
  * `h`, `hex`, `hexidecimal`: any of these will use formatting suitable for hecho etc
  * `c`, `color`, `colour`, `col`, `name`: any of these will use formatting suitable for cecho etc
  * `d`, `dec`, `decimal`: any of these will use formatting suitable for decho
  * anything else: set to anything else and color formatting will be skipped
* width
  * how many characters wide should we format to? Defaults to `80`
* cap
  * what characters should we use for the 'endcap' . Defaults to empty string `""`
* capColor
  * what color should we use for the 'endcap' . Defaults to the appropriate white for formatType
* spacer
  * what character should we use to fill empty space when padding length. Must be a single character, more than that and any padding for space will be bloated accordingly. Defaults to a literal space character.
* spacerColor
  * what color should we use for the spacer? Defaults to the appropriate white for formatType
* textColor
  * what color should the formatted text itself be? Defaults to the appropriate white for formatType
* alignment
  * How to align the actual text within the width? 
  * Valid options are "center", "left", and "right". Defaults to `"center"`
* nogap
  * boolean. should we put a literal space character between the spacer and text being formatted? Defaults to `false`.
* inside
  * boolean. Should the padding to achieve width be inside the endcap, or outside the endcap? Defaults to `false`
* mirror
  * boolean. Should the endcap be reverse for the right side? such that `<<` becomes `>>` etc. Defaults to `true`.

## The functions themselves

### demonnic:fText(options, str)
* options is a table of formatter options, as described above. 
  * example `{ alignment = "center", width = 20 }`
* the string you would like to format

### demonnic:cfText(options, str)
like demonnic:fText() but formatType defaults to appropriate for cecho

### demonnic:dfText(options, str)
like demonnic:fText() but formatType defaults to appropriate for decho

### demonnic:hfText(options, str)
like demonnic:fText() but formatType defaults to appropriate for hecho

## demonnic:align(options, str)
like demonnic:fText() but wrap defaults to false

## demonnic:calign(options, str)
like demonnic:cfText() but wrap defaults to false

## demonnic:dalign(options, str)
like demonnic:dfText() but wrap defaults to false

## demonnic:halign(options, str)
like demonnic:hfText() but wrap defaults to false

Please see [fText examples](https://github.com/demonnic/fText/wiki/fText-Examples) for examples with pictures =)