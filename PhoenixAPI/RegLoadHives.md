# RegLoadHives

Mount Source and Build registry hives.

After running this command the following registry hives will be mounted under HKLM as:

| Argument | Description |
| --- | --- |
| Tmp_Default | The WinPE `DEFAULT` (HKCU) hive. |
| Tmp_Drivers | The WinPE `DRIVERS` hive. |
| Tmp_Software | The WinPE `SOFTWARE` (HKLM\Software) hive. |
| Tmp_System | The WinPE `SYSTEM` (HKLM\System) hive. |
| Tmp_Install_Default | The source Install.wim `DEFAULT` (HKCU) hive. |
| Tmp_Install_Drivers | The sourceInstall.wim `DRIVERS` hive. |
| Tmp_Install_Software | The sourceInstall.wim `SOFTWARE` (HKLM\Software) hive. |
| Tmp_Install_System | The source Install.wim `SYSTEM` (HKLM\System) hive. |

## Syntax

```pebakery
RegLoadHives
```

### Arguments

None.

## Return Codes

None.

## Remarks

It is recommended to use `RegUnloadHives` to unload hives loaded by this command.

## Related

[RegUnloadHives](./RegUnloadHives.md)

## Examples

### Example 1


```pebakery

Echo,"Configuring %ScriptTitle%..."
RegLoadHives

RegWrite,HKLM,0x4,"Tmp_Default\Software\mySoft","Language","en-US"
RegWrite,HKLM,0x1,"Tmp_Software\mySoft","InstallDir","C:\mySoft"

RegUnloadHives

```