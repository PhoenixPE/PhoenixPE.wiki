# FileCopyEx

Copy a single file and it's .mui/mun files (if they exist) from a specified directory.

## Syntax

```pebakery
FileCopyEx,<SourcePath>,<DestPath>
```

### Arguments

| Argument | Description |
| --- | --- |
| SourcePath | Full path to the source file to copy. **Wildcards are NOT supported.** |
| DestPath | Full path to the destination. |

## Return Codes

None.

## Remarks

If the command fails the build will halt.

## Related

## Examples

### Example 1

```pebakery

FileCopyEx,"%TargetDir%\Windows\Boot\PXE\bootmgr.exe","%OutputDir%\boot\"

```