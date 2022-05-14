# JSONDelete

Delete a JSON value.

## Syntax

```pebakery
JSONDelete,<JSONFile>,<Path>
```

### Arguments

| Argument | Description |
| --- | --- |
| JSONFile | Full path to the JSON filed to edit. |
| Path | GJSON Path notation used to locate the value to delete. |

## Return Codes

None.

## Remarks

For help with GJSON Path Notation see [Path Syntax Help](https://github.com/tidwall/gjson/blob/master/SYNTAX.md).

## Related

[JSONCompact](./JSONCompact.md), [JSONPretty](./JSONPretty.md), [JSONRead](./JSONRead.md), [JSONWrite](./JSONWrite.md)

## Examples

### Example 1

```pebakery

JSONDelete,"C:\Temp\Test.json","JS_FILEEXPLORER.4th_filename"

```