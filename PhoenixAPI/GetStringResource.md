# GetStringResource

Extract a string resource from an executable file.

## Syntax

```pebakery
GetStringResource,<Source>,<StringID>[,NOERR]
```

### Arguments

| Argument | Description |
| --- | --- |
| Source | The full path to the binary containing the string resource (.exe, .dll, .mui, .mun, .sys, etc.). |
| StringID | ID of the string resource to extract. eg. `1000` |
| NOERR | (Optional) Do not Halt on error, just return the exit code passed by GeStringResource.exe |

## Return Codes

| Variable | Description |
| --- | --- |
| #r | One of the following: |
| | 0 - Success |
| | 1 - Could not load exe |
| | 2 - Could not load string |
| | 3 - Could not create .ini file |
| | 4 - Could not write string |
| | 99 - Syntax Error |

## Remarks

## Related

## Examples

### Example 1

```pebakery

GetStringResource,"%TargetPrograms%\%ProgramFolder%\%ProgramExe",64800
Echo,#r

```