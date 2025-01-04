# GetBinaryResource

Extract a binary resource from an executable file.

## Syntax

```pebakery
GetBinaryResource,<Source>,<ResourceType>,<ResourceID>,<OutputPath>[,NOERR]
```

### Arguments

| Argument | Description |
| --- | --- |
| Source | The full path to the source file (.exe, .dll, .mui, .mun, .sys, etc.). |
| ResourceType | Can be a named resource type eg. RT_RCDATA or an ordinal number prefixed with `#` eg. `#100` |
| ResourceID | ID of the resource to extract. eg. `NTDRIVER`, `RC_DATA`, or `#1000` |
| OutputPath | The full path where the resource will be saved. |
| NOERR | (Optional) Do not Halt on error, just return the exit code passed by GetBinaryResource.exe |

## Return Codes

| Variable | Description |
| --- | --- |
| #r | One of the following: |
| | 0 - Success |
| | 1 - Could not load exe |
| | 2 - Could not find resource |
| | 3 - Could not load resource |
| | 4 - Could not lock resource |
| | 5 - Could not save resource to file |
| | 99 - Syntax Error |

## Remarks

## Related

## Examples

### Example 1

Extract a resource by ID.

```pebakery

GetBinaryResource,"%TargetPrograms%\%ProgramFolder%\%ProgramExe","BINRES","RCDBGSYS","%TargetSystem32%\drivers\Dbgv.sys"

```

Extract a resource by ordinal.

### Example 2

```pebakery

GetBinaryResource,"%ProjectTemp%\%ProgramFolder%\Files.exe","DAT","#135","%PEPrograms%\%ProgramFolder%\Agent.exe"

```