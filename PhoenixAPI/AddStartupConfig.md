# AddStartupConfig

Add a free-form line(s) of code to the startup config (PhoenixPE.au3).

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

See the AutoIt3 documentation for command syntax.

Note that in order to use commands or constants that require a UDF the UDF must be included in PhoenixPE.au3. For complex operations you might want to consider using a custom PhoenixPE-UserConfig.au3 file.

Be sure to escape double quotes, percents, etc.

## Related

## Examples

### Example 1

Run a program on startup.

```pebakery

AddStartupConfig,PreShell,"SetSplashText(#$qRunning MyApp...#$q)#$xRunProgramWait(@SystemDir & #$q\MyApp.exe#$q, #$q--doSomething#$q, @ScriptDir, @SW_HIDE)"

```

### Example 2

Modify the registry during startup.

```
AddStartupConfig,PostConfig,"RegWrite(#$qHKLM\SYSTEM\SomeKey#$q, #$qSomeValue#$q, #$qREG_DWORD#$q, 0)"
```

### Example 3

This example demonstrates how to insert multiple commands at once to be run in sequence.
1. Set the splash text
1. Modify a registry entry
1. Run a program
1. Modify a registry entry again

```pebakery

AddStartupConfig,Network,"SetSplashText(#$qStarting Network List Service...#$q)#$xRegWrite(#$qHKLM\SYSTEM\Setup#$q, #$qSystemSetupInProgress#$q, #$qREG_DWORD#$q, 0)#$xRunProgramWait(@SystemDir & #$q\Net.exe#$q, #$qStart netprofm#$q, @ScriptDir, @SW_HIDE)#$xRegWrite(#$qHKLM\SYSTEM\Setup#$q, #$qSystemSetupInProgress#$q, #$qREG_DWORD#$q, 1)"

```

