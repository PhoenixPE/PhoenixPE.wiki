# WebGet

Downloads files from the Internet.

This command is an extended version of the builtin PEBakery `WebGet` command. It utilizes Aria2 as the download engine and is useful for URL's that include javascript based redirects or CDN protection such as CloudFlare.

Unless you require the extended functionality it is recommended to use the native `WebGet` command.

## Syntax

```pebakery
WebGet,<URL>,<DestPath>[,<HashType>=<HashDigest>][,Referer=<URL>][,TimeOut=<Int>][,UserAgent=<Agent>][,FTP-User=][,FTP-Password=][,FTP-Type=][,FTP-Passive=][,NOERR]
```

### Arguments

Optional arguments may be specified in any order.

| Argument | Description |
| --- | --- |
| URL | URL of the file to download. Valid URI's are `HTTP`, `HTTPS`, `FTP`, `SFTP`. |
| DestPath | The full path where the downloaded file will be saved. If the path does not exist it will be created. If the file exists it will be overwritten. |
| Hash Verification | **(Optional)** Downloads can be verified by validating the hash value of the downloaded file in the form of `<HashType>=<HashDigest>`. |
| | HashType= - Hash type to calculate. Supported hash types: `MD5`, `SHA1`, `SHA256`, `SHA384`, `SHA512`. |
| | HashDigest - The Hash digest used to verify the downloaded file. |
| Referer= | **(Optional)** Set an http referrer (Referer). |
| TimeOut= | **(Optional)** The time-span (in seconds) to wait for a response before the request times out. **Default:** 10 |
| UserAgent= | **(Optional)** Set a custom User-Agent string used to identify PEBakery to the website. |
| FTP-User= | **(Optional)** Set the FTP/SFTP user. Default: `anonymous`. |
| FTP-Password= | **(Optional)** Set the FTP/SFTP password. Default: `PhoenixPE`. |
| FTP-Passive= | **(Optional)** Use passive mode in FTP. Default: `true`. This option is ignored for SFTP transfers. |
| FTP-Type= | **(Optional)** Set the FTP transfer type. Supported values are: `binary` or `ascii`. Default: `binary`. This option is ignored for SFTP transfers. |

### Flags

Flags may be specified in any order.

| Flag | Description |
| --- | --- |
| NOERR | **(Optional)** Do not halt the build if the download fails. It will be the script developer's responsibility to handle the situation gracefully. |

### Return Codes

| Variable | Description |
| --- | --- |
| #r | When used in conjunction with the NOERR flag the return code can be tested and corrective action taken when a failure occurs. |
| | 0 - The request was successful. |
| | Non-Zero - Aria2 exit code reference: https://aria2.github.io/manual/en/html/aria2c.html#exit-status |

## Remarks

No checks are done to ensure that the local machine has a valid Internet connection or that there is enough disk space to download the file. If required these tests can be made using PEBakery's *Conditional Operators*.

It is normally not necessary to modify User-Agent strings used to identify an application or browser to the website, however some strict or poorly behaved websites may have issues with various User-Agent strings. If you encounter this situation you may set a custom User-Agent to work around the issue.

The WebGet User-Agent is resolved in the following order:

1 The User-Agent defined by the `UserAgent=` argument (per-command).
1 Aria2 default user agent of `aria2/%VERSION` where $VERSION is replaced by the Aria2 program version.

## Related

## Examples

### Example 1

```pebakery
// zlib source code will be downloaded to %BaseDir%\zlib.tar.gz.
WebGetEx,"https://zlib.net/zlib-1.2.11.tar.gz","%BaseDir%\zlib.tar.gz"

// Downloaded tar.gz file will be validated with its SHA256 digest.
WebGetEx,"https://zlib.net/zlib-1.2.11.tar.gz","%BaseDir%\zlib.tar.gz",SHA256=c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1

// Download zlib.tar.gz and specify timout and referer
WebGetEx,"https://zlib.net/zlib-1.2.11.tar.gz","%BaseDir%\zlib.tar.gz",Referer=https://www.google.com,Timeout=30

// Download from a SFTP server with Username/Password
WebgetEx,"sftp://zlib.net/zlib-1.2.11.tar.gz","%BaseDir%\zlib.tar.gz","FTP-User=TestUser","FTP-Password=Passw0rd"

// Download from an anonymous FTP server
WebgetEx,"ftp://zlib.net/zlib-1.2.11.tar.gz","%BaseDir%\zlib.tar.gz"
```
