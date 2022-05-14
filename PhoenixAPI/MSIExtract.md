# MSIExtract

Extract files from an .msi installer.

## Syntax

```pebakery
MSIExtract,<SetupFile>,<DestDir>
```

### Arguments

Optional arguments may be specified in any order.

| Argument | Description |
| --- | --- |
| SetupFile | The .msi file to unpack. |
| DestDir | The full path to the directory where the files will be unpacked. |

## Return Codes

None.

## Remarks

If unpacking fails the build will halt.

## Related

## Examples

### Example 1

```pebakery

Echo,"Extracting %ScriptTitle%..."
MSIExtract,"%ProgramsCache%\%ProgramFolder%\Setup.exe","%ProjectTemp%\%ProgramFolder%"

```
