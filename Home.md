# Welcome to the PSComputerAuditing wiki!

There are intended to be 3 cmdlets (advanced functions).

### The first is to Get-ComputerSecurityAudit.
This will fetch relevant information directly from the computer using WMI/CIM, the registry and any other resources found on the machine itself.

### The second is to get data from Active Directory
This will fetch data from AD, such as enabled, last logon timestamp.

### The third is to get data from WSUS
Start with last report timestamp, then calculated number of updates needed and number failed.
