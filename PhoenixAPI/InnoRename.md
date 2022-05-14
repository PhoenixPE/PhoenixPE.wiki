# InnoRename

Rename extracted Inno Setup files.

## Syntax

```pebakery
InnoRename,<Path>,<Filter>,<Suffix>[,NOREC]
```

### Arguments

Optional arguments may be specified in any order.

| Argument | Description |
| --- | --- |
| Path | The full path to the extracted InnoSetup Files. |
| Filter | Comma delimited list of file types to include. eg. *.dll,*.exe |
| Suffix | A number representing the group of files to process. eg. `1` |
| NOREC | (Optional) Do not recurse sub-directories. |

## Return Codes

None.

## Remarks

An Inno Setup installer may contain several identical files (possibly under different names). Inno Setup stores only one copy of such files, so identical files are unpacked with an incremental suffix eg. myfile,1.exe  myfile,2.exe  myfile,3.exe etc.
If the installer contains files for multiple processor architectures, you will need to determine which suffix is used for the architecture you are interested in. This can be accomplished with tools such as exeinfope or CFF Explorer. Note that sub-folders may use a different suffix then the parent folder for the same architecture.

You can use the InnoRename command to bulk rename the files with the suffix you want and remove the others with the InnoCleanup command. Once this has been accomplished you can then copy the entire directory or groups of files, instead of having to copy and rename each file individually.

## Related

[InnoCleanup](./InnoCleanup.md), [InnoExtract](./InnoExtract.md), [Innounp](./Innounp.md)

## Examples

### Example 1

```pebakery

// Sort out Arch Specific files
If,%SourceArch%,Equal,x64,Begin
  InnoRename,"%ProjectTemp%\%ProgramFolder%\{app}","*.dll",1
  InnoRename,"%ProjectTemp%\%ProgramFolder%\{app}","*.exe,*.sys",2
End
Else,Begin
  // x86
  InnoRename,"%ProjectTemp%\%ProgramFolder%\{app}","*.dll",2
  InnoRename,"%ProjectTemp%\%ProgramFolder%\{app}","*.exe,*.sys",1
End

// cleanup any leftover files
InnoCleanup,"%ProjectTemp%\%ProgramFolder%\{app}","*.dll,*.exe,*.sys"

```
