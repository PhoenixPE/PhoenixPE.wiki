# DirDeleteEx

Deletes a specific directory. If the directory does not exist, the script continues without error.

If the command fails (e.g., the directory contains files that are locked by another app), a dialog prompts the user:

|Choice| Result |
| --- | --- |
| Yes | Retries the deletion. |
| No | Halts the build. |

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

[[FileDeleteEx]]

## Examples

### Example 1

```pebakery

DirDeleteEx,"C:\Temp"

```
