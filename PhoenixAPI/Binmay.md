# Binmay

Binary Search and Replace Tool.

This command is a wrapper for Binmay.exe and passes any arguments directly to the executable.
You are responsible for checking the return code and handling any errors.

## Syntax

```pebakery
Binmay,<Args>[,<WorkDir>]
```

### Arguments

| Argument | Description |
| --- | --- |
| Args | The arguments to pass to the Binmay executable. |
| WorkDir | The full path to the working directory. Default is the exe path. |

## Return Codes

| Variable | Description |
| --- | --- |
| #r | ExitCode provided by the Binmay application. |

## Remarks

Make sure to escape double-quotes, percent, etc. in Args.

See the [Binmay documentation](https://github.com/slorelee/binmay) for more details on Binmay.exe arguments.

## Related

None.

## Examples

### Example 1

```pebakery

Echo,"Patching file..."
Binmay,"-u #$q%TargetPrograms%\%ProgramFolder%\%ProgramExe%#$q -s 650078007000 -r 880078006000"
If,Not,#r,Equal,0,Halt,"Error: Failed to patch [%ProgramFile%]."

```
