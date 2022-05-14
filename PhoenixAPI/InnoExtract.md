# InnoExtract

Extract files from an Inno Setup installer.

## Syntax

```pebakery
InnoExtract,<SetupFile>,<DestDir>[,<Args>]
```

### Arguments

Optional arguments may be specified in any order.

| Argument | Description |
| --- | --- |
| SetupFile | The inno-setup file to unpack. |
| DestDir | The full path to the directory where the files will be unpacked. |
| PASSWORD=<Password> | Password required to decrypt the setup file. (-p) |
| CDIR=<CurrentDir> | Notifies innounp that you are only interested in paths from the current directory and below. (-c) |
| LIST=<FileList.txt> | Instructs innounp to use a list file to determine the files to extract (@listfile) |

## Return Codes

None.

## Remarks

If unpacking fails the build will halt.

## Related

[InnoCleanup](./InnoCleanup.md), [Innounp](./Innounp.md), [InnoRename](./InnoRename.md)

## Examples

### Example 1

```pebakery

Echo,"Extracting %ScriptTitle%..."
InnoExtract,"%ProgramsCache%\%ProgramFolder%\Setup.exe","%ProjectTemp%\%ProgramFolder%"

```

### Example 2

Unpack a password protected setup file.

```pebakery

Echo,"Extracting %ScriptTitle%..."
InnoExtract,"%ProgramsCache%\%ProgramFolder%\Setup.exe","%ProjectTemp%\%ProgramFolder%",PASSWORD=1234

```

### Example 3

Unpack only files from the _{app}_ directory of a setup file.

```pebakery

Echo,"Extracting %ScriptTitle%..."
InnoExtract,"%ProgramsCache%\%ProgramFolder%\Setup.exe","%ProjectTemp%\%ProgramFolder%",CDIR=#$q{app}\#$q

```
