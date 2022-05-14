# XMLUpdate

Update the value of an existing Attribute/Element

The XPath must exist in order for the value to be updated.

## Syntax

```pebakery
XMLUpdate,<XMLFile>,<XPath>,<Value>,[NOERR]
```

### Arguments

| Argument | Description |
| --- | --- |
| XMLFile | Full path to the .xml filed to edit. |
| XPath | XPath (XML Path Language) query used to locate the Attribute/Element to delete. |
| Value | New Value. |
| NOERR | NOERR - Don't Halt on errors. (Use if you intend to handle errors yourself). |

## Return Codes

| Variable | Description |
| --- | --- |
| #r | Returns of the the following: |
| | `0` - Success |
| | `1` - Failure |
| | `2` - Invalid Arguments |
| | `3` - Invalid XML File |
| | `4` - Library Exception |
| | `5` - Internal Error |
| | `-99999999` - XPath does not exist |

## Remarks

If the command fails the build will halt unless the `NOERR` parameter is specified.

For more information about using XPath syntax check out this [XPath Tutorial](https://www.w3schools.com/xml/xpath_intro.asp).

## Related

[XMLAdd](./XMLAdd.md), [XMLDelete](./XMLDelete.md), [XMLRename](./XMLRename.md)

## Examples

### Example 1

```pebakery

XMLUpdate,%config.xml%,"NotepadPlus/GUIConfigs/GUIConfig[@name='stylerTheme']/@path","X:\Users\Default\AppData\Roaming\Notepad++\themes\DarkModeDefault.xml",NOERR
If,#r,Equal,-99999999,Begin
  // Node <GUIConfig name='DarkMode'> does not exist, we need to create it
  XMLAdd,SubNode,%config.xml%,"NotepadPlus/GUIConfigs","elem","GUIConfig",""
  XMLAdd,Insert,%config.xml%,"NotepadPlus/GUIConfigs/GUIConfig[not(@name)]","attr","name","stylerTheme"
  XMLAdd,Append,%config.xml%,"NotepadPlus/GUIConfigs/GUIConfig[@name='stylerTheme']","attr","path","X:\Users\Default\AppData\Roaming\Notepad++\themes\DarkModeDefault.xml"
End

```