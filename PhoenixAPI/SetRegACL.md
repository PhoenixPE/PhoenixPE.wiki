# SetRegACL

Take ownership and grant full control for "Everyone" on a registry key.

## Syntax

```pebakery
SetRegACL,<Path>
```

### Arguments

| Argument | Description |
| --- | --- |
| Path | Registry key to modify. The hive must already be mounted. |

## Return Codes

None.

## Remarks

If the command fails the build will halt.

## Related

[SetFileACL](./SetFileACL.md)

## Examples

### Example 1

```pebakery

SetRegACL,"HKLM\Tmp_System"

```