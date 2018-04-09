
`Import-Module .\Posh-SentinelOne.psm1 -ArgumentList <tenant>,<proxy=optional>`

> This module is self-updating, it will automatically check the git repository for a new version and update it.  

To disable the self update functionality, before importing the module do the following

1. Open Posh-SentinelOne.psd1
2. Locate the following line of code

```
# Script files (.ps1) that are run in the caller's environment prior to importing this module.
ScriptsToProcess = @("SelfUpdate.ps1")
```
3. Change the code to this

```
# Script files (.ps1) that are run in the caller's environment prior to importing this module.
#ScriptsToProcess = @("SelfUpdate.ps1")
```