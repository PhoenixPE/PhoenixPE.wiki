# JSONRead

Read a JSON value.

## Syntax

```pebakery
JSONRead,<JSONFile>,<Path>[,NOERR]
```

### Arguments

| Argument | Description |
| --- | --- |
| JSONFile | Full path to the JSON filed to read. |
| Path | GJSON Path notation used to locate the value to read. |
| NOERR | (Optional) Don't Halt on errors. (Use if you intend to handle errors yourself).

## Return Codes

| Token | Description |
| --- | --- |
| #r | Returns the value of <Path> |

## Remarks

For help with GJSON Path Notation see [Path Syntax Help](https://github.com/tidwall/gjson/blob/master/SYNTAX.md).

## Related

[[JSONCompact]], [[JSONDelete]], [[JSONPretty]], [[JSONWrite]]

## Examples

### Example 1

```pebakery

JSONRead,"C:\Temp\Test.json","JS_FILEEXPLORER.4th_filename"
Set,%Value%,#r
Message,Return [%Value%]

```