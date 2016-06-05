ALWAYS REFER TO THE OFFICAL KB https://support.microsoft.com/en-us/kb/3143326 


# Summary

Update 1603 for Cloud Platform System (CPS) 1.0 Premium includes updates for Windows Server 2012 R2, System Center 2012 R2 and Windows Azure Pack, in addition to functionality that allows you to run a Health Check on the stamp before you do an update. The list of updates is included at the bottom of the article.  Additionally, there is new functionality that will allow you to run a compliance scan to ensure updates are installed successfully.  

Note there are driver and firmware updates included in this update package, in addition to configuration updates.

# More information

To install update 1603 for CPS Premium 1.0, follow these steps. This update procedure assumes that you have already installed Update 2.0. 

# Step 1: Prepare the package

Follow the steps in the "Prepare the patching environment" section of the CPS Administrators Guide that was provided by your account team. 

It is important that you do not start the update process, but rather run the Health Check described in the next step.

# Step 2: Run the Patch & Update Health Check and address any discovered issues

In the "Update the computers" section of the CPS Premium Administrators Guide, complete "Step 1: Run a health check and fix any discovered issues." This includes new functionality to check for and disable any running backup jobs.

**IMPORTANT**: Do not start the update process, but rather run the Health Check, fix any discovered issues, and stop any running backup jobs.

# Step 3: Install the prerequisite VMM hotfix before you install Update 1603

**IMPORTANT**: If you have already installed Update 2.1 or higher requiring the VMM hotfix described below, you can skip this step.  If you are using CPS 1.0 with only Update 2 installed you must complete this step.

## How to apply the private hotfix for VMM 2012 R2 

The highly available VMM role Rack_Prefix-HA-VMM clustered role has two nodes, Rack_Prefix-VMM-01 and Rack_Prefix-VMM-02. In the instructions, we refer to these as Node1 and Node2. 

1. From the specified location, copy the HostMode_Hotfix.exe file to a folder on a Console VM, such as C:\HostModeHotfix.  
2. Double-click the HostMode_Hotfix.exe file, review the EULA, and then click Yes to accept.   
3. Choose a folder to store the extracted files, such as C:\HostModeHotfix, and then click OK.   
4. Determine the passive VMM node. To do this, open a Windows PowerShell ISE session and run the following script, where is your stamp prefix:
 
	```
$prefix = $ENV:COMPUTERNAME.split('-')[0]
$VmmServerName = "$prefix-HA-VMM" 
$vmmServer = Get-SCVMMServer -ComputerName $VmmServerName 
$activeNode = $vmmServer.ActiveVMMNode 
$passiveNodes = @() 
$vmmServer.FailoverVMMNodes | ForEach-Object { if($_.ToLower() -ne $activeNode.ToLower()){ $passiveNodes += $_ } } 
Write-Host "Active Node: $activeNode" -ForegroundColor Green
Write-Host "Passive Node: $passiveNodes" -ForegroundColor Green 

	```

	This script returns the server name of the passive VMM node. (In our example, we will assume that initially, Node2 is the passive node.) 

5. In File Explorer, browse to the following folder on the passive node:
	```
	\\Rack_Prefix-VMM-0#>\c$\Program Files\Microsoft System Center 2012 R2\Virtual Machine Manager\bin 
	```

6. Make backup copies of the following files in the \bin folder:
	* Engine.Common.dll 
	* Utils.dll

7. In the VMM console, determine which host (in the management cluster) the passive VMM node is running on.   
8. Open Hyper-V Manager, connect to the management cluster host that you identified in the previous step, and connect to the passive VMM node.   
9. On the VMM node, type powershell to open an elevated Windows PowerShell session, and then run the following commands:  

	```
    Stop-Service SCVMMService Stop-Service SCVMMAgent 
	```

10. Verify that the services have stopped. To do this, run the following commands:

	```
    Get-Service SCVMMService Get-Service SCVMMAgent
	``` 
	
	Verify that the status of each is Stopped
	If you're prompted to close the System Center Management Service Host process, click Ignore.


11. On the Console VM, browse to the following folder on the passive node:
	```
	\\Rack_Prefix-VMM-0#>\c$\Program Files\Microsoft System Center 2012 R2\Virtual Machine Manager\bin 
	```
12. In the \bin folder, replace the following files with the new versions of the files that you extracted from the hotfix package:
	* Engine.Common.dll
	* Utils.dll 
13. On the passive VMM node, run the following command to start the services:
	```
    Start-Service SCVMMAgent
	```
	Note the SCVMMService will not start when the passive VMM server node is not active. The SCVMMService starts only when the node becomes the Active node. This is by design. 

14. In Failover Cluster Manager, initiate a failover. This will make Node1 become the new passive node and Node2 (which has already been updated) become the active node.  
15. Open Failover Cluster Manager, and then connect to the -CL-VMM cluster.   
16. Click Roles. The Roles pane displays the active node in the Owner Node column. Right-click the active node, point to Move, and then click Select Node. Select the other node, and make sure that the status changes to Running for the new active node. This may take a few seconds.  
17. Follow steps 6–13 to update the VMM files on the new passive node (in this example, Node1).   

To revert the patch (if necessary):  

1. On the passive VMM node, stop the SCVMMService service, and then stop the SCVMMAgent service.  
2. Replace the files under your Virtual Machine Manager Install directory with your backup files.  
3. Start the SCVMMAgent service.   
4. Start the SCVMMService service.   
5. In Failover Cluster Manager, initiate a failover of the -HA-VMM clustered role.   
6. Repeat steps A–D on the new passive node.  

# Step 4: Run the P&U update package

In the "Update the computers" section of the CPS Administrators Guide, follow "Step 2: Apply the P&U update package" and "Step 3: Post-update clean up" to apply Update 1603. 

Note that starting with Update 1603, P&U automatically runs a health check as part of the update process. You can control what happens if critical Operations Manager alerts are discovered by changing the value of the –ScomAlertAction parameter. See the Administrators Guide for more details.

After patching completes, remember to enable DPM agents if you disabled them earlier (as described in the Administrators Guide).

# Step 5:  Run an optional Compliance Scan

To run a compliance scan, pass the following flag:

    \\SU1_InfrastructureShare1<CPSPU Folder Name>\Framework\PatchingUpgrade\Invoke-PURun.ps1 -PUCredential $cred -ComplianceScanOnly

The compliance scan output is written to the following location where the update package was extracted, for example: "PURoot"\MissingUpdates.json

# Step 6: Update network switch firmware

**IMPORTANT**: Only customers running CPS Premium with 2014 hardware (S4810 and S55 switches) need to update switch firmware for Update 1603.

To update the network switch firmware, follow the steps in the "Update network switch firmware" section of the CPS Premium Administrators Guide.

# Step 7: Update the F5 load balancer firmware

To update the network switch firmware, follow the steps in the "Update F5 load balancer firmware" section of the CPS Premium Administrators Guide.

# Updates for Windows Server 2012 R2

- "STATUS_CONNECTION_RESET" error when an application reads a file in Windows Server 2012 R2 or Windows Server 2012 R2 https://support.microsoft.com/en-us/kb/3076950 

- MS15-105: Description of the security update for Hyper-V: September 8, 2015 https://support.microsoft.com/en-us/kb/3087088

- MS15-109: Description of the security update for Windows Shell: October 13, 2015 https://support.microsoft.com/en- us/kb/3080446

- Hyper-V host crashes and has errors when you perform a VM live migration in Windows 8.1 and Windows Server 2012 R2 https://support.microsoft.com/en- us/kb/3031598

- Files aren't fully optimized and a deduplication cache lock contention issue occurs in Windows Server 2012 R2 https://support.microsoft.com/en-us/kb/3094197

- MS15- 115: Description of the security update for Windows: November 10, 2015 https://support.microsoft.com/en-us/kb/3097877

- MS15-128 and MS15-135: Description of the security update for Windows kernel-mode drivers: December 8, 2015 https://support.microsoft.com/en- us/kb/3109094

- MS15-127: Security update for Microsoft Windows DNS to address remote code execution: December 8, 2015 https://support.microsoft.com/en-us/kb/3100465

- MS15-133: Description of the security update for Windows PGM: December 8, 2015 https://support.microsoft.com/en-us/kb/3109103

- MS15-132: Description of the security update for Windows: December 8, 2015 https://support.microsoft.com/en-us/kb/3108347

- MS15-128: Description of the security update for the .NET Framework 3.5 in Windows 8.1 and Windows Server 2012 R2: December 8, 2015 https://support.microsoft.com/en-us/kb/3099864

- MS15- 132: Description of the security update for Windows: December 8, 2015 https://support.microsoft.com/en-us/kb/3108381

- MS16-008: Description of the security update for Windows Kernel: January 12, 2016 https://support.microsoft.com/en- us/kb/3121212

- MS16-007: Description of the security update for Windows: January 12, 2016 https://support.microsoft.com/en-us/kb/3110329

- MS16-007: Description of the security update for Windows: January 12, 2016 https://support.microsoft.com/en- us/kb/3121918

- MS16-005: Description of the security update for Windows kernel-mode drivers: January 12, 2016 https://support.microsoft.com/en-us/kb/3124001

- Hyper-V integration components update for Windows virtual machines that are running on a Windows 10-based host - https://support.microsoft.com/en-us/kb/3063109

- Space doesn't regenerate upon reallocation in Windows Server 2012 R2 - https://support.microsoft.com/en-us/kb/3090322 

- Site-to-site VPN goes down in Windows 8.1 or Windows Server 2012 R2 - https://support.microsoft.com/en-us/kb/3091402 

- System fails back to a host copy instead of an array copy or storages go down after LUN reset in Windows Server 2012 R2 - https://support.microsoft.com/en-us/kb/3121261

- All disks in a storage pool can't be brought online in a Windows Server 2012 R2-based cluster - https://support.microsoft.com/en-us/kb/3123538

- MS16-035:  Description of the security update for the .NET Framework 3.5 in Windows 8.1, Windows RT 8.1, and Windows Server 2012 R2: March 8, 2016 - https://support.microsoft.com/en-us/kb/3135985

- MS16-035: Description of the security update for the .NET Framework 3.5 in Windows 8.1 and Windows Server 2012 R2: March 8, 2016 - https://support.microsoft.com/en-us/kb/3135991

- MS16-035: Description of the security update for the .NET Framework 4.5.2 in Windows 8.1, Windows RT 8.1, and Windows Server 2012 R2: March 8, 2016 - https://support.microsoft.com/en-us/kb/3135994

- MS16-028: Description of the security update for Windows PDF Library: March 8, 2016 - https://support.microsoft.com/en-us/kb/3137513

- MS16-033: Description of the security update for Windows USB mass storage class driver: March 8, 2016 - https://support.microsoft.com/en-us/kb/3139398

- MS16-034: Description of the security update for Windows kernel-mode drivers: March 8, 2016 - https://support.microsoft.com/en-us/kb/3139852

- MS16-032: Description of the security update for the Windows Secondary Logon Service: March 8, 2016 - https://support.microsoft.com/en-us/kb/3139914

- MS16-030: Description of the security update for Windows OLE: March 8, 2016 - https://support.microsoft.com/en-us/kb/3139940

- MS16-026: Description of the security update for graphic fonts: March 8, 2016 - https://support.microsoft.com/en-us/kb/3140735

- MS16-019: Description of the security update for the .NET Framework 3.5 in Windows 8.1 and Windows Server 2012 R2: February 9, 2016 - https://support.microsoft.com/en-us/kb/3122651

- MS16-019: Description of the security update for the .NET Framework 4.5.2 in Windows 8.1, Windows RT 8.1, and Windows Server 2012 R2: February 9, 2016 - https://support.microsoft.com/en-us/kb/3122654

- MS16-012: Description of the security update for Windows PDF Library: February 9, 2016 - https://support.microsoft.com/en-us/kb/3123294

- MS16-014: Description of the security update for Windows 8.1 and Windows Server 2012 R2: February 9, 2016 - https://support.microsoft.com/en-us/kb/3126434

- MS16-017: Description of the security update for Remote Desktop display driver: February 9, 2016 - https://support.microsoft.com/en-us/kb/3126446

- MS16-014: Description of the security update for Windows Vista, Windows Server 2008, Windows 7, Windows Server 2008 R2, Windows Server 2012, Windows 8.1, and Windows Server 2012 R2: February 9, 2016 - https://support.microsoft.com/en-us/kb/3126587

- MS16-014: Description of the security update for Windows Vista, Windows Server 2008, Windows 7, Windows Server 2008 R2, Windows Server 2012, Windows 8.1, and Windows Server 2012 R2: February 9, 2016 - https://support.microsoft.com/en-us/kb/3126593

- MS16-021: Security update for NPS RADIUS server to address denial of service: February 9, 2016 - https://support.microsoft.com/en-us/kb/3133043

- MS16-018: Description of the security update for Windows kernel-mode drivers: February 9, 2016 - https://support.microsoft.com/en-us/kb/3134214

- MS16-020: Security update for Active Directory Federation Services to address denial of service: February 9, 2016 - https://support.microsoft.com/en-us/kb/3134222

# Updates for System Center 2012 R2 and the Windows Azure Pack

- Update Rollup 9 for System Center 2012 R2 Data Protection Manager - https://support.microsoft.com/en-us/kb/3112306  
- Update Rollup 9 for System Center 2012 R2 Operations Manager - https://support.microsoft.com/en-us/kb/3129774  
- Update Rollup 9 for System Center 2012 R2 Orchestrator - Service Provider Foundation - https://support.microsoft.com/en-us/kb/3133705  
- Update Rollup 9 for System Center 2012 R2 Virtual Machine Manager - https://support.microsoft.com/en-us/kb/3129784  
- Security Update Rollup 9.1 for Windows Azure Pack - https://support.microsoft.com/en-us/kb/3146301  

# Hardware Updates
Firmware and driver updates have been incorporated in the Microsoft Patch and Update Framework (P&U) for this release. As part of the P&U process, every node is updated to have the most current, tested version of firmware or drivers to help ensure optimal system performance. 

The following is a list of automated firmware updates that are applied as part of CPS 1.0 Update 1603:

Component|Platform|Version
--- | --- | ---
LSI 9207-8e (Dell Part # 4G89X)|R620|2.00.78.00  
LSI 9207-8e (Dell Part # 4G89X)|R620 v2|2.00.78.00  
LSI 9207-8e (Dell Part # 4G89X)|R630|2.00.78.00  
BMC|C6220 II|2.62  
BIOS|C6320|1.1.4  
IDRAC8|C6320|2.30.30.30  
iDRAC7|R620|2.30.30.30  
iDRAC7|R620 v2|2.30.30.30  
BIOS|R630|1.5.4  
iDRAC8|R630|2.30.30.30  
LifeCycle Controller2|R630|2.30.30.30  
PERC H330|R630|25.4.0.0015  
Toshiba Phoenix M2 MU P/N K41XJ|R630|A3AF  
Active Fabric Manager (AFM)|Force10|AFM-CPS-2.0.0.0PX
Switch|S4810|9.9.0.0
Switch|S55|8.3.5.6
Load Balancer|VIPRION 2150|11.5.3 HF2
Load Balancer|VIPRION 2100|11.5.3 HF2  

Note the version of the VMM Service Template in this update:  3.2.8238.0

## Configuration changes
Node|Update|
--- | --- 
Storage|Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\spaceport\Parameters" -Name ResetInterval -Type DWord -Value 20000  
Storage|Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\spaceport\Parameters" -Name ResetUnresponsiveTimeout -Type DWord -Value 10000

## Using P&U to target specific subsystems
To invoke P&U and either include or exclude specific subsystems, perform the following using one of the examples below.  

To update the "SCOM" subsystem only, you would pass (below).  Note "PU" is always required.
```
.\Invoke-PURun.ps1 -IncludeSubsystems @("PU", "SCOM") –PUCredential $credential
```
To exclude the "SCOM" subsystem on an update run, you would pass (below).  Note "PU" is not required for exclude.
```
.\Invoke-PURun.ps1 -excludeSubsystems @("SCOM") –PUCredential $credential
```
