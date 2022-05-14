# RegCopyDriver

Copy the driver entries from the INSTALL.WIM driver database to the target registry driver database.
Both the DRIVERS hive and SYSTEM\Drivers store are processed.

## Syntax

```pebakery
RegCopyDriver,<filename.inf>
```

### Arguments

| Argument | Description |
| --- | --- |
| InfFile | The name of the driver's .inf file. |

## Return Codes

None.

## Remarks

Registry hives Tmp_Install_Drivers, Tmp_Install_System, Tmp_Drivers, Tmp_System must be loaded before calling.

## Related

[RequireDriver](./RequireDriver.md), [RegLoadHives](./RegLoadHives.md), [RegUnLoadHives](./RegUnLoadHives.md)

## Examples

### Example 1

```pebakery

Echo,"Configuring %ScriptTitle%..."
RegLoadHives

RegCopyDriver,display.inf
RegCopyDriver,displayoverride.inf

RegUnloadHives

```