# AddStartupConfig

Add a free-form line of code to the startup config (PhoenixPE.au3).

## Syntax

```pebakery
AddStartupConfig,<RunGroup>,<Code>,<Position>
```

### Arguments

| Argument | Description |
| --- | --- |
| RunGroup | One of the following: |
|| `PreShell` - Run before the shell (ie. Explorer) is loaded. |
|| `PostShell` - Run after the shell is loaded. |
|| `Network` - Run during network initialization. |
| Code | Free-from line of AutoIt3 code to be inserted. Be sure to escape quotes, etc. Use `#$x` to insert multiple lines in one statement. |
| Position | (Optional) One of the following: |
|| `Append` - (Default) Place the code at the end of the run group. |
|| `Prepend` - Place the code at the start of the run group. |

## Return Codes

None.

## Remarks

None.

## Related

## Examples

### Example 1

Run a program on startup.

```pebakery

AddStartupConfig,Network,"SetSplashText(#$qStarting Network List Service...#$q)#$xRegWrite(#$qHKLM\SYSTEM\Setup#$q, #$qSystemSetupInProgress#$q, #$qREG_DWORD#$q, 0)#$xRunProgramWait(@SystemDir & #$q\Net.exe#$q, #$qStart netprofm#$q, @ScriptDir, @SW_HIDE)#$xRegWrite(#$qHKLM\SYSTEM\Setup#$q, #$qSystemSetupInProgress#$q, #$qREG_DWORD#$q, 1)"

```

