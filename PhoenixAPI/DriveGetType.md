# DriveGetType

Get the drive type (Fixed/Removable,etc).

## Syntax

```pebakery
DriveGetType,<DriveLetter>
```

### Arguments

| Argument | Description |
| --- | --- |
| Drive Letter | The drive letter to query. |

## Return Codes

| Token | Description |
| --- | --- |
| #r | Success returns one of the following values: |
|| Unknown |
|| Removable |
|| Fixed |
|| Network |
|| CDROM |
|| RAMDisk |

## Remarks

If the command fails the build will halt.

## Related

None.

## Examples

### Example 1

```pebakery

DriveGetType,"C:"

```
