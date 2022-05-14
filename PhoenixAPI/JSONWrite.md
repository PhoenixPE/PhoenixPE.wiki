# JSONWrite

Set/Modify an JSON value.

## Syntax

```pebakery
JSONWrite,<JSONFile>,<Path>,<Value>
```

### Arguments

| Argument | Description |
| --- | --- |
| JSONFile | Full path to the JSON filed to read. |
| Path | GJSON Path notation used to locate the value to read. |
| Value | The value to write. |

## Return Codes

None.

## Remarks

For help with GJSON Path Notation see [Path Syntax Help](https://github.com/tidwall/gjson/blob/master/SYNTAX.md).

## Related

[JSONCompact](./JSONCompact.md), [JSONDelete](./JSONDelete.md), [JSONPretty](./JSONPretty.md), [JSONWrite](./JSONWrite.md)

## Examples

### Example 1

```pebakery

JSONWrite,"C:\Temp\Test.json","JS_FILEEXPLORER.4th_filename","explorer++.exe"

```