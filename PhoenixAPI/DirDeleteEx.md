# DirDeleteEx

Delete a directory if it exists.

If the DirDelete commands fails, for example if a file or folder is open in another application or Explorer then give the user a meaningful error message and a chance to correct the problem.

## Syntax

```pebakery
DirDeleteEx,<Directory>
```

### Arguments

| Argument | Description |
| --- | --- |
| Directory | The full path to the directory to delete. |

## Return Codes

None.

## Remarks

If the command fails the build will halt.

## Related

[FileDeleteEx](./FileDeleteEx.md)

## Examples

### Example 1

```pebakery

DirDeleteEx,"C:\Temp"

```
