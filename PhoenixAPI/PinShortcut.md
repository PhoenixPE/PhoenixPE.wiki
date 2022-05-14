# PinShortcut

Pin a shortcut to the taskbar or start menu.

## Syntax

```pebakery
PinShortcut,<Location>,<Position>,<ProgramExe>
```

### Arguments

| Argument | Description |
| --- | --- |
| Location | One of the following: |
|| `StartMenu` - Pin to the start menu. |
|| `Taskbar` - Pin to the taskbar. |
| Position | One of the following: |
|| `Auto` - (Default) Automatically determine the pin position. |
|| `0-99` - Pin the shortcut to a specific position [0-99]. |
| ProgramExe | The full path to the program to be executed. |

## Return Codes

None.

## Remarks

### Programs located on removable media ###
Normally Windows does not allow Pins to target an executable located on removable media (CD/DVD/USB). To get around this restriction we trick Windows by creating a symlink on the RamdDive (B:\) to the _Y:\Programs_ folder. Consequently, this requires that the build have the RamDrive enabled, or the Pin operation will fail. If you don't want to enable the RamDrive and still want to Pin a program you must set your program to `RunFromRam`.

## Related

[AddShortcut](./AddShortcut.md)

## Examples

### Example 1

Pin an application to the taskbar in the first unused position.

```pebakery

PinShortcut,Taskbar,Auto,"%PEPrograms%\%ProgramFolder%\%ProgramExe%"

```

### Example 2

Pin an application to the taskbar in position #1.

```pebakery

PinShortcut,StartMenu,0,"#$pwindir#$p\Explorer.exe"

```