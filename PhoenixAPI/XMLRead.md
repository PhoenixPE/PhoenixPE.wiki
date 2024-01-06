# XMLRead

Read an XML value.

## Syntax

```pebakery
XMLRead,<XMLFile>,<XPath>[,NOERR]
```

### Arguments

| Argument | Description |
| --- | --- |
| XMLFile | Full path to the XML filed to read. |
| XPath | XPath (XML Path Language) query used to locate the value to read. |
| NOERR | (Optional) Don't Halt on errors. (Use if you intend to handle errors yourself).

## Return Codes

| Token | Description |
| --- | --- |
| #r | Returns the value of <XPath> |

## Remarks

For more information about using XPath syntax check out this [XPath Tutorial](https://www.w3schools.com/xml/xpath_intro.asp).

## Related

[[XMLAdd]], [[XMLDelete]], [[XMLRename]], [[XMLUpdate]]

## Examples

### Example 1

```pebakery

XMLRead,"C:\Temp\Test.xml","//_:SSIDConfig/_:SSID/_:name/text()"
Set,%Value%,#r
Message,Return [%Value%]

```