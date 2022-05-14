# Innounp

Execute Innounp (Inno Setup Unpacker) with the provided arguments.

This command is a wrapper for Innounp.exe and passes any arguments directly to the executable.
You are responsible for checking the return code and handling any errors.
Unless you need advanced features such extracting using a @filelist or filemask it is recommended to use the InnoExtract macro instead.

## Syntax

```pebakery
Innounp,<Args>[,<WorkDir>]
```

### Arguments

| Argument | Description |
| --- | --- |
| Args | The arguments to pass to the Innounp executable. |
| WorkDir | The full path to the working directory. Default is the exe path. |

## Return Codes

| Variable | Description |
| --- | --- |
| #r | ExitCode provided by the Innounp application. |

## Remarks

Make sure to escape double-quotes, percent, etc. in Args.

See the Innounp documentation for more details on innounp.exe arguments.

## Related

[InnoExtract](./InnoExtract.md)

## Examples

### Example 1

```pebakery

Echo,"Extracting %ScriptTitle%..."
Innounp,"-x -b -a -d#$q%TargetPrograms%\%ProgramFolder%#$q -c#$q{app}\Winpe64\#$q #$q%ProgramsCache%\%ProgramFolder%\%SetupFile%#$q {app}\Winpe64\*.*"
If,Not,#r,Equal,0,Halt,"Error: Failed to extract [%SetupFile%]."

```