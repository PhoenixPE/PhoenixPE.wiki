# XMLDelete

Delete an XML path/value.

## Syntax

```pebakery
XMLDelete,<XMLFile>,<XPath>
```

### Arguments

| Argument | Description |
| --- | --- |
| XMLFile | Full path to the .xml filed to edit. |
| XPath | XPath (XML Path Language) query used to locate the Attribute/Element to delete. |

## Return Codes

None.

## Remarks

If the command fails the build will halt.

For more information about using XPath syntax check out this [XPath Tutorial](https://www.w3schools.com/xml/xpath_intro.asp).

## Related

[XMLAdd](./XMLAdd.md), [XMLRename](./XMLRename.md), [XMLUpdate](./XMLUpdate.md)

## Examples

### Example 1

```pebakery

// Add a Subnode called GUIConfig under GUIConfigs
XMLDelete,%config.xml%,"NotepadPlus/GUIConfigs"

```