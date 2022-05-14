# JSONRead

Read a JSON value.

## Syntax

```pebakery
JSONRead,<JSONFile>,<Path>
```

### Arguments

| Argument | Description |
| --- | --- |
| JSONFile | Full path to the JSON filed to read. |
| Path | GJSON Path notation used to locate the value to read. |

## Return Codes

| Token | Description |
| --- | --- |
| #r | Returns the value of <Path> |

## Remarks

For help with GJSON Path Notation see [Path Syntax Help](https://github.com/tidwall/gjson/blob/master/SYNTAX.md).

## Related

[JSONCompact](./JSONCompact.md), [JSONDelete](./JSONDelete.md), [JSONPretty](./JSONPretty.md), [JSONWrite](./JSONWrite.md)

## Examples

### Example 1

```pebakery

JSONRead,"C:\Temp\Test.json","JS_FILEEXPLORER.4th_filename"
Set,%Value%,#r
Message,Return [%Value%]

```