# RequireFileEx

Extract files and their .mui/mun files (if they exist) from Install.wim

Wildcards (?, *) are supported.

## Syntax

```pebakery
RequireFileEx,<Action>,<FilePath>[,NOMUI]
```

### Arguments

| Argument | Description |
| --- | --- |
| Action | One of the following: |
|| `AppendList` - Append the file to a list (bulk extraction). You must call RequireFileEx,ExtractList in order to perform the actual extraction of the list. |
|| `ExtractFile` - Single file extraction |
|| `ExtractList` - Extract the list created with AppendList |
| FilePath | Path to the file to extract relative to the root of Install.wim |
| NOMUI | (Optional) Don't extract .mui files. |

## Return Codes

None.

## Remarks

Using _AppendList_ vastly improves extraction speed, as all files in the list can be extracted in one pass instead of one file at a time.
Commands do not need to be concurrent, you can continue to call `RequireFileEx,AppendList` as often as you like to add files to the list, then extract them all at once at the end of your script.

Hint: If you know the file to be extracted isn't localized you can save a some time by not checking for .mui files that don't exist.

## Related

[RequireFile](./RequireFile.md)

## Examples

### Example 1

Extract a single set of unlocalized files.

```pebakery

Echo,"Extracting..."
RequireFileEx,ExtractFile,\ProgramData\Microsoft\User Account Pictures\user*.*,NOMUI

```

### Example 2

Bulk extract a list of files.

```pebakery

Echo,"Processing..."
// Append files to the bulk extraction list
RequireFileEx,AppendList,\Windows\System32\iernonce.dll
RequireFileEx,AppendList,\Windows\System32\ole32.dll
// Conditional extraction
If,%someValue%,Equals,%something%,RequireFileEx,AppendList,\Windows\System32\mylib.dll

// Extract
Echo,"Bulk Extracting..."
RequireFileEx,ExtractList

```
