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
| Hotkey | (Optional) Keyboard sequence (ex. Ctrl + Alt + L) used to active the shortcut. (See Remarks)|
| Tooltip | (Optional) Tooltip Text. |

## Return Codes

None.

## Remarks

### Hotkey format

Hotkeys for windows shortcuts are of the following form: `Ctrl+Alt+X`, `Ctrl+Shift+X`, `Shift+Alt+X`, `Ctrl+NumPadKey`, or `Alt+NumPadKey` where `X` represents a letter, number, punctuation, or function key. If you specify an invalid form, Windows typically defaults to `Ctrl+Alt`

Note that Windows distinguishes number pad keys from regular number and punctuation keys. You should try and avoid assignments that may conflict with standard application hotkeys.

Windows prohibits ESC, ENTER, TAB, SPACEBAR, PRINT SCREEN, SHIFT, or BACKSPACE from being used in hotkeys.


| Command | Resulting Key |
| --- | --- |
| `^` | The CTRL keystroke, therefore `^!a` would set the hotkey to `Ctrl+Alt+A`. Note that CTRL is case sensitive, `^A` is not the same as `^a`. |
| `!` | An ALT keystroke, therefore `!a` would set the hotkey to `Alt+a`. Note that ALT is case sensitive, `!A` is not the same as `!a`. |
| `+` | The SHIFT keystroke, therefore `!+a` would set the hotkey to `Alt+Shift+a`. |
| `#` | The Windows keystroke, therefore `#r` would set the hotkey to `Win+R`. |
| `{!}` | ! |
| `{#}` | # |
| `{+}` | + |
| `{^}` | ^ |
| `{{}` | { |
| `{}}` | } |
| `{ALT}` | ALT |
| `{DELETE}` or `{DEL}` | DELETE | 
| `{UP}` | Up arrow. |
| `{DOWN}` | Down arrow. |
| `{LEFT}` | Left arrow. |
| `{RIGHT}` | Right arrow. | 
| `{HOME}` | HOME |
| `{END}` | END |
| `{INSERT}` or `{INS}` | INSERT | 
| `{PGUP}` | PageUp |
| `{PGDN}` | PageDown |
| `{F1}` - `{F12}` | Function keys. | 
| `{LWIN}` | Left Windows key. |
| `{RWIN}` | Right Windows key. | 
| `{PAUSE}` | PAUSE |
| `{NUMPAD0}` - `{NUMPAD9}` | Numpad digits. | 
| `{NUMPADMULT}` | Numpad Multiply. | 
| `{NUMPADADD}` | Numpad Add. |
| `{NUMPADSUB}` | Numpad Subtract. |
| `{NUMPADDIV}` | Numpad Divide. |
| `{NUMPADDOT}` | Numpad period. |
| `{APPSKEY}` | Windows App key. | 
| `{LALT}` | Left ALT key. |
| `{RALT}` | Right ALT key. |
| `{LCTRL}` | Left CTRL key. |
| `{RCTRL}` | Right CTRL key. |

## Related

[[PinShortcut]]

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

AddShortcut,StartMenu,"System","ImDisk Control Panel","#$pWinDir#$p\System32\imdisk.cpl","","#$pWinDir#$p","%WinDir%\System32\imdisk.cpl",-1,Minimized,"^!i","Configure Imdisk"

```