# RequireDriver

Copy the driver support files and driver entries from the INSTALL.WIM driver database to the target registry driver database.
Both the DRIVERS hive and SYSTEM\Drivers store are processed.

## Syntax

```pebakery
RequireDriver,<filename.inf>,[NOREG]
```

### Arguments

| Argument | Description |
| --- | --- |
| InfFile | The name of the driver's .inf file. |
| NOREG | (Optional) Don't copy registry (services & driver database). |

## Return Codes

None.

## Remarks

Registry hives Tmp_Install_Drivers, Tmp_Install_System, Tmp_Drivers, Tmp_System must be loaded before calling.

## Related

[RegCopyDriver](./RegCopyDriver.md), [RegLoadHives](./RegLoadHives.md), [RegUnLoadHives](./RegUnLoadHives.md)

## Examples

### Example 1

```pebakery

Echo,"Configuring %ScriptTitle%..."
RegLoadHives

RequireDriver,display.inf
RequireDriver,displayoverride.inf,NOREG

RegUnloadHives

```