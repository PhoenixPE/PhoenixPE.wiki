# AddShortcut

Create Shortcuts for programs in PE.

## Syntax

```pebakery
AddShortcut,<Type>,<StartMenuFolder>,<Title>,<PathProgramExe>,[Parameters],[WorkDir],[IconPath],[IconIndex],[State],[Hotkey],[Tooltip]
```

### Arguments

Arguments marked as _(Optional)_ must be specified if there are succeeding arguments.

| Argument | Description |
| --- | --- |
| Type | One of the following: |
|| `Desktop` - The shortcut will be created on the desktop. |
|| `StartMenu` - The shortcut will be created in the start menu. |
|| `QuickLaunch` - The shortcut will be created in the Quick Launch folder. (Used by WinXShell) |
| StartMenuFolder | The name of the start menu folder where the shortcut will be created. |
| Title | The name of the shortcut. |
| ProgramExe | The full path to the program to be executed. |
| Parameters | (Optional) Parameters that will be passed to the program. |
| WorkDir | (Optional) The work directory for the program. |
| IconPath | (Optional) The full path to file containing the icon. |
| IconIndex | (Optional) For files containing multiple icons this is Index of the icon to use. |
| WindowState | (Optional) One of the following: |
|| `Normal` - Start the program normally. |
|| `Minimized` - Start the program minimized to the taskbar. |
|| `Maximized` - Start the program maximized. |
| Hotkey | (Optional) Keyboard sequence used to active the shortcut. `Ctrl + Alt <Letter>`|
| Tooltip | (Optional) Tooltip Text. |

## Return Codes

None.

## Remarks

None.

## Related

[PinShortcut](./PinShortcut.md)

## Examples

### Example 1

Simple desktop shortcut creation

```pebakery

AddShortcut,Desktop,,"Launch myProgram","C:\myProgram.exe"

```

### Example 2

Simple start menu shortcut creation

```pebakery

AddShortcut,StartMenu,"someFolder","Launch myProgram","C:\myProgram.exe"

```

### Example 3

Advanced start menu example calling a commandline sequence and selecting the shortcut icon from a .dll file.

```pebakery

AddShortcut,StartMenu,%txt_StartMenuFolder_InitNetwork%,%txt_ShortcutName_InitNetwork%,"cmd.exe","/C @Echo InitializeNetwork... & wpeutil.exe InitializeNetwork & pause",,"#$pSystemRoot#$p\system32\imageres.dll",170,,,"Initialize Network Settings"

```

### Example 4

Advanced start menu example, all parameters.

```pebakery

AddShortcut,StartMenu,"System","ImDisk Control Panel","#$pWinDir#$p\System32\imdisk.cpl","","#$pWinDir#$p","%WinDir%\System32\imdisk.cpl",-1,Minimized,"Ctrl + Alt + I","Configure Imdisk"

```