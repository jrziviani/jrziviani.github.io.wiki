# Installing Chocolatey
* https://chocolatey.org/install#individual
```Powershell
PS C:\Users\user> iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

# Using Chocolatey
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