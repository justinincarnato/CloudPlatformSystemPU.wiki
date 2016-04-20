### Note: this series of steps need to be applied to all storage nodes. Tenant workloads should not be impacted during this out-of-band application of Fast Fail v2.

1.	Create elevated remote PowerShell session to one of the storage nodes 

2.	Create a temp directory to copy the KB3121261, KB3123538, and LSI driver: 
mkdir C:\TempUpdates
3.	Unzip and copy the update files/driver files to "C:\TempUpdates" 

4.	Suspend storage node
Suspend-ClusterNode -name <StorageNodeName>

5.	Install the LSI driver using:
pnputil.exe -i -a lsi_sas2.inf
6.	Install the FFv2 KB using:
wusa Windows8.1-KB3121261-v2-x64.msu
7.	Install the cluster KB using:
wusa Windows8.1-KB3123538-x64.msu
8.	Set the FFv2 related RegKey using:
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\spaceport\Parameters" -Name ResetInterval -Type DWord -Value 20000
9.	Set the FFv2 related RegKey using:
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\spaceport\Parameters" -Name ResetUnresponsiveTimeout -Type DWord -Value 10000
10.	Restart the machine for changes to take effect
Restart-Computer

11.	Reconnect elevated remote PowerShell session to the same storage node

12.	Verify FFv2 hotfixes:
PowerShell Command	Expected Output
Get-WmiObject Win32_PNPSignedDriver  | ? Manufacturer -match 'LSI Corp'	Version = 2.00.78.00
Get-HotFix | ? HotFixId -eq "KB3121261"	True
Get-HotFix | ? HotFixId -eq "KB3123538"	True
(Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\spaceport\Parameters\").ResetInterval	20000
(Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\spaceport\Parameters\").ResetUnresponsiveTimeout	10000

13.	Resume storage node:
Resume-ClusterNode -name <StorageNodeName>

14.	Repeat Steps 1-13 for next storage node
