# XMLRename

Rename a value in an XML file.

The XPath must exist in order for the value to be Renamed.

## Syntax

```pebakery
XMLRename,<XMLFile>,<XPath>,<Value>
```

### Arguments

| Argument | Description |
| --- | --- |
| XMLFile | Full path to the .xml filed to edit. |
| XPath | XPath (XML Path Language) query used to locate the Attribute/Element to delete. |
| Value | New Value. |

## Return Codes

None.

## Remarks

If the command fails the build will halt.

For more information about using XPath syntax check out this [XPath Tutorial](https://www.w3schools.com/xml/xpath_intro.asp).

## Related

[XMLAdd](./XMLAdd.md), [XMLDelete](./XMLDelete.md), [XMLUpdate](./XMLUpdate.md)

## Examples

### Example 1

```pebakery

// Add a Subnode called GUIConfig under GUIConfigs
XMLRename,%config.xml%,"NotepadPlus/GUIConfigs","Configs"

```