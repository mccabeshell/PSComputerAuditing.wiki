This is still in development.

This relates to the file ComputerAuditClasses.ps1.

# Properties
The file contains a class called ComputerAudit. In addition to general properties, it contains properties that relate specifically to AD and WSUS. This was created to avoid the need to have separate classes in each cmdlet, or define the same class in multiple cmdlets. It also avoids the need to combine all these classes into another class or PSCustomObject within a Controller script.

# Methods
These were added out of a problem where the main cmdlet Get-ComputerAudit may not be able to connect to the remote computer, because for example it has been switched off by a user when they went home. Some of the data obtained directly from a computer remotely, is also stored in Active Directory and WSUS, such as IP Address and Operating System. Therefore, these are methods allow this data to be retrieved from AD or WSUS without need for multiple cmdlets. AD and WSUS specific data can be retrieved in two other methods, again avoiding the need for multiple cmdlets.

## How to use these Methods
These methods do not return values, they update certain properties of the class, using data from AD or WSUS.

Create an instance of the ComputerAudit class, as follows.

$ComputerAudit = New-Object ComputerAudit

Then you need to populate the ComputerName property as all Methods use this to pass to their relevant data source, i.e. AD or WSUS. This can be done as follows.

$ComputerAudit.ComputerName = $ComputerName

Now, just call the method, passing in values for any parameters, for example:

$ADServer = 'DC01'
$ComputerAudit.GetADComputer($ADServer)


## List of Methods & their Action

### GetADComputer
From Active Directory, gets values for and sets the properties to that value for DNSName, ADEnabled & ADLastLogonTime.

### GetIPAndOsDataFromAD
From Active Directory, gets and sets properties IPAddress, OperatingSystem, OperatingSystemVersion & OperatingSystemServicePack.

### GetIPAndOsDataFromWsus
From WSUS, gets and sets properties IPAddress, OperatingSystem & OperatingSystemVersion.

### GetWsusComputerSummary
From WSUS, gets and sets properties WsusLastUpdated, WsusInstalledCount, WsusInstalledPendingRebootCount, WsusDownloadedCount, WsusFailedCount, WsusNotInstalledCount & WsusTotalNeededCount.

This is the most complex as it has 3 parameters and you need to know the correct values for UpdateClassification. The method will check value you pass in for that parameter and check them against the Classifications on the WSUS server. It will throw an error if one does not match and no data will be fetched from the server. For example, 'Critical Updates' is correct but 'Critical Update' is not and would cause an error.

$UpdateServer = 'WSUSServer01'
$UpdateServerPortNumber = 8530
$UpdateClassification = 'Critical Updates','Security Updates'

$ComputerName = 'PC01'
$ComputerAudit = New-Object ComputerAudit
$ComputerAudit.ComputerName = $ComputerName
$ComputerAudit.GetWsusComputerSummary($UpdateServer,$UpdateServerPortNumber,$UpdateClassification)