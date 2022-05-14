# SetFileACL

Set Windows security to give full control for "Everyone" on a file or directory.

## Syntax

```pebakery
SetFileACL,<Path>
```

### Arguments

| Argument | Description |
| --- | --- |
| Path | The file or directory to modify. |

## Return Codes

None.

## Remarks

If the command fails the build will halt.

## Related

[SetRegACL](./SetRegACL.md)

## Examples

### Example 1

```pebakery

SetFileACL,"C:\Windows\System32\notepad.exe"

```