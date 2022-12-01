# Remote Powershell
```Powershell
# [host]
PS> Enable-PSRemoting -Force
PS> Set-Item wsman:\localhost\client\trustedhosts -Value <guest ip address>
PS> Restart-Service WinRM

# [guest]
PS> Set-Item wsman:\localhost\client\trustedhosts -Value <host ip address>
PS> Restart-Service WinRM
PS> Enter-PSSession <host ip address>
[host ip address]: PS C:\>
```

# Chocolatey
## Installing
* https://chocolatey.org/install#individual
```Powershell
PS C:\Users\user> iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

## Using
* Listing packages, installing, updating and removing
```Powershell
PS C:\Users\user> choco list # list all available packages

PS C:\Users\user> choco list --local-only
Chocolatey v0.11.3
chocolatey 0.11.3
fzf 0.28.0
2 packages installed.

PS C:\Users\user> choco install fzf
PS C:\Users\user> choco upgrade fzf
PS C:\Users\user> choco uninstall fzf
```

# WSL
## Mounting/Unmounting Filesystems
* In PowerShell (Admin)
```Powershell
PS C:\Users\user> # list all disks attached in Windows
PS C:\Users\user> wmic diskdrive list brief
Caption                             DeviceID            Model                               Partitions  Size
INTEL SSDSCKKF256H6 SATA 256GB      \\.\PHYSICALDRIVE0  INTEL SSDSCKKF256H6 SATA 256GB      3           256052966400
Seagate Expansion SCSI Disk Device  \\.\PHYSICALDRIVE1  Seagate Expansion SCSI Disk Device  2           1000202273280

PS C:\Users\user> # mount the desired disk partition
PS C:\Users\user> wsl --mount \\.\PHYSICALDRIVE1 --partition 2
The disk \\.\PHYSICALDRIVE1 was successfully mounted under the name 'PHYSICALDRIVE1p2'. The mountpoint can be found under the path pointed to by the automount setting (default: /mnt/wsl).
To unmount and detach the disk, run 'wsl --unmount \\.\PHYSICALDRIVE1'.
```
* Open the WSL Linux shell (files can be accessed from the Windows Explorer too).
* Close the WSL and unmount the filesystem.
```Powershell
PS C:\Users\user> # unmount the partition after closing the Linux shell
PS C:\Users\user> wsl --unmount \\.\PHYSICALDRIVE1
```

# PowerShell
## Get-ChildItem
* Like "find".
  * Examples:
```Powershell
PS C:\amps> Get-ChildItem -Recurse -Filter main.cpp

    Directory: C:\Users\jziviani\Devel\amps\sample

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          12/20/2021 10:51 AM            908 main.cpp

    Directory: C:\Users\jziviani\Devel\amps\test

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          12/20/2021 10:51 AM            288 main.cpp
```
* Where clause:
```Powershell
PS C:\Users\jziviani\Devel\amps> Get-ChildItem -Recurse | where Name -Match main.cpp$

    Directory: C:\Users\jziviani\Devel\amps\sample

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          12/20/2021 10:51 AM            908 main.cpp

    Directory: C:\Users\jziviani\Devel\amps\test

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          12/20/2021 10:51 AM            288 main.cpp

PS C:\amps> Get-ChildItem -Recurse | where Length -gt (50 * 1024)

    Directory: C:\Users\jziviani\Devel\amps\.vscode

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          12/20/2021 10:51 AM        3567616 slnx.sqlite

PS C:\amps> Get-ChildItem -Recurse |
>> where Length -gt (50 * 1kb) |
>> Select-Object Directory,Name,@{Name="Size (MiB)"; Expression={[math]::round(($_.Length/1mb), 1)}}

Directory                            Name        Size (MiB)
---------                            ----        ----------
C:\Users\jziviani\Devel\amps\.vscode slnx.sqlite        3.4
```

## Select-String
* Basically a version of `find ... | xargs grep`.
* Examples:
```Powershell
PS C:\amps> Select-String -Path "src/*.cpp" -Pattern "std::string"
src\compiler.cpp:791:                    std::string data = context_.stack_pop_string_or("");
src\compiler.cpp:803:                    std::string data = context_.stack_pop_string_or("");
src\compiler.cpp:842:                    std::string index = context_.stack_pop_string_or("");
...
```
* In PowerShell everything is an object. So, each response is an object and can be expanded:
```Powershell
PS C:\amps> Select-String -Path "src/*.cpp" -Pattern "std::string" | Select-Object * -First 1 

IgnoreCase : True
LineNumber : 791
Line       :                     std::string data = context_.stack_pop_string_or("");
Filename   : compiler.cpp
Path       : C:\Users\jziviani\Devel\amps\src\compiler.cpp
Pattern    : std::string
Context    : 
Matches    : {0}

PS C:\amps> Select-String -Path "src/*.cpp" -Pattern "std::string" | Select-Object -ExpandProperty Line -First 1   
                    std::string data = context_.stack_pop_string_or("");

PS C:\amps> Select-String -Path "src/*.cpp" -Pattern "std::string" | Select-Object -ExpandProperty Matches -First 1

Groups    : {0}
Success   : True
Name      : 0
Captures  : {0}
Index     : 20
Length    : 11
Value     : std::string
ValueSpan :

PS C:\amps> Select-String -Path "*.*" -Pattern "LinkedAppId" |           # find LinkedAppId in anything
>> Sort-Object Line |                                                    # sort by the "Line" field (result from Select-String)
>> Select-Object @{Name="Line";Expression={$_.Line.Substring(26, 36)}} | # format Line field using C# function
>> Get-Unique -AsString                                                  # remove duplicates

Line
----

3c8e478f-21ca-493a-b87c-c7366d664d54
f0fed9e3-e180-4f6f-96bb-972a8dccbf37
```
* Show only some fields:
```Powershell
PS C:\amps> Select-String -Path "src/*.cpp" -Pattern "std::string" | Select-Object Filename,LineNumber,Line 

Filename     LineNumber Line
--------     ---------- ----
compiler.cpp        791                     std::string data = context_.stack_pop_string_or("");
compiler.cpp        803                     std::string data = context_.stack_pop_string_or("");
compiler.cpp        842                     std::string index = context_.stack_pop_string_or("");
compiler.cpp        843                     std::string id = context_.stack_pop_string_or("");

PS C:\amps> Select-String -Path "src/*.cpp" -Pattern "std::string" | Select-Object Filename,LineNumber,Line -First 3 

Filename     LineNumber Line
--------     ---------- ----
compiler.cpp        791                     std::string data = context_.stack_pop_string_or("");
compiler.cpp        803                     std::string data = context_.stack_pop_string_or("");
compiler.cpp        842                     std::string index = context_.stack_pop_string_or("");
```
* Print the context (lines before and after the match)
```Powershell
PS C:\amps> Select-String -Path "src/*.cpp" -Pattern "engine::render" -Context 2

  src\engine.cpp:57:    }
  src\engine.cpp:58:
> src\engine.cpp:59:    std::string engine::render(const user_map &um)
  src\engine.cpp:60:    {
  src\engine.cpp:61:        return compiler_.generate(scanner_.get_metainfo(), um);
```
* Search recursively
```Powershell
PS E:\> Get-ChildItem -Path "*.cs" -Recurse |
> ForEach-Object {Select-String -Path "$($_.FullName)" -Pattern "Pattern"} |
> Select-Object Path
```