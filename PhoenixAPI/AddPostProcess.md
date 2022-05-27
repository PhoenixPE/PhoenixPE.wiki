# AddPostProcess

Define a section to process during Build Post-Process.

## Syntax

```pebakery
AddPostProcess,<Script>,<Section>
```

### Arguments

| Argument | Description |
| --- | --- |
| Script | The full path to the script containing the section to process. |
| Section | The name of the section to process. |

## Return Codes

None.

## Remarks

This command adds EXEC entries to %ProjectTemp%\PostProcessCommands.script

The %ProjectTemp%\PostProcessCommands.script is run at the end of a build process, right before the .wim file captured.

It can be useful to run commands at the end of the build that may depend on the result of scripts that have not run at the time of the calling script.

## Related


## Examples

### Example 1

In the following example the `PostProcess-PatchOpenShell` section will be executed at the end of the project build. This is useful because at the time this script is processing the Open-Shell script has not processed, so StartMenu.exe will not be extracted until later in the build.

```pebakery

[Process]
AddPostProcess,%ScriptFile%,PostProcess-PatchOpenShell

[PostProcess-PatchOpenShell]
Echo,"Patch Open-Shell Menu..."
RunFromRam
Set,%StrExplorer%,"65 00 78 00 70 00 6C 00 6F 00 72 00 65 00 72 00 2E 00 65 00 78 00 65 00 00 00 00 00"
Set,%StrWinXShell%,"57 00 69 00 6E 00 58 00 53 00 68 00 65 00 6C 00 6C 00 2E 00 65 00 78 00 65 00 00 00"
ShellExecute,Hide,"%Tools%\%HostArch%\binmay.exe","-u #$q%TargetPrograms%\Open-Shell\StartMenu.exe#$q -s #$q%StrExplorer%#$q -r #$q%StrWinXShell%#$q"

```
