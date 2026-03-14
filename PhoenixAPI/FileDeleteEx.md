# FileDeleteEx

Deletes a specific file. If the file does not exist, the script continues without error.

If the command fails (e.g., the file is locked by another app), a dialog prompts the user:

|Choice| Result |
| --- | --- |
| Yes | Retries the deletion. |
| No | Halts the build. |

## Syntax

```pebakery
FileDeleteEx,<File>
```

### Arguments

| Argument | Description |
| --- | --- |
| File | The full path to the file to delete. |

## Return Codes

None.

## Remarks

None.

## Related

[[DirDeleteEx]]

## Examples

### Example 1

```pebakery

FileDeleteEx,"C:\Temp\someFile.ini"

```
