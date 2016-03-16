# Summary

Our new update 1603 for Cloud Platform System (CPS) Standard includes updates for Windows Server 2012 R2, System Center 2012 R2 and the Windows Azure Pack in addition to functionality that allows you to run a Health Check on the stamp before you do an update.  The list of updates is included at the bottom of the article.

# More Information
CPS Standard includes the Patch and Update (P&U) Framework. This framework enables you to easily update the infrastructure components of the CPS Standard stamp with minimal or no disruption to tenant workloads. The framework automates the installation of software, driver, and firmware updates on the physical hosts and the infrastructure VMs.     

NOTE: The P&U framework does not update tenant VMs.  

When the P&U framework runs, it does the following:  
* Orchestrates the updates so that they are performed in the correct order.   
* Automatically puts servers in and out of maintenance mode during servicing.  
* Validates components when servicing is complete.      

The framework installs approved software updates for the following products on all infrastructure hosts and VMs:   
* Windows Server  
* Windows Azure Pack  
* System Center  
* SQL Server  

If the package also includes firmware and driver updates, the framework installs the approved firmware and driver updates on the physical cluster nodes.  

IMPORTANT: Do NOT install Windows Server, Windows Azure Pack, System Center, and SQL Server updates by using any other method than the P&U framework. You must only install update packages that Microsoft and <OEM NAME HERE> have tested and approved for CPS Standard.  

## How to check which update package is installed  
To check the version of the update package that is currently installed on the stamp, do the following:  
1. On the Console VM, open the DeploymentManifest.xml file at the path:  C:\Program Files\Microsoft Cloud Solutions\DeployDriver\Manifests    
2. At the top of the file, look for the following entries:    
* "Version=": This is the version of the OEM-provided update package.  
* "MicrosoftVersion=": This is the version of the Microsoft-specific updates that were incorporated into the OEM-provided update package, for example:  "MicrosoftVersion":  "1.0.1601.21000"
* The third value (1601 in this example), indicates the year and month of the Microsoft update package.

## How to obtain the update packages
'OEM name here' releases the approved updates as CPS Standard P&U packages. To see if a new update package is available, see 'OEM link'.  

## When to run the update package  
You should run the update package during a scheduled maintenance window when there is low activity. There will be associated downtime for the infrastructure VMs if the package installs updates that require a server restart on the VMs. 
Because the patch and update mechanism does not target tenant workloads for software updates, tenant VMs should not typically experience downtime. However, if an update package contains driver and firmware updates, there may be associated downtime. Check the information that is provided with the update package.  

## Prepare the patching environment
You must first prepare the environment. To do this, you must verify that you have an account that has the required permissions to run the framework, extract the P&U package to the correct share on the stamp, and verify that Group Policy settings will not block any driver updates (if the package contains firmware/driver updates).  

### Step 1: Prepare user account for patching   
1. On a computer that has the Active Directory Users and Computers snap-in installed, log on as a domain administrator or as a user who has delegated permissions to the organizational unit (OU) for the CPS Standard stamp.   
2. Add the user account that you want to use for patching to the 'Prefix'-Setup-Admins group in the OU for the stamp (Parent OU\StampPrefix OU).  

### Step 2: Set up the environment for the P&U update package    
1. You must copy the P&U update package to the correct location, and then run a Windows PowerShell script to set up the environment.   
2. Download the update package to * a location that you can access from the Console VM.  
3. Log on to the Console VM using the account that is a member of <Prefix>-Setup-Admins.  
4. Browse to the 'Prefix'\SFS\Share01 share, and create a folder to store the update package, such as PU_#, where # is the number or some other identifier of the specific update package. For example, (where 1603 represents the year/month): \\'Prefix'\SFS\Share01\PU_1603  
5. You must use Share01. To find the name of the Scale-Out File Server (SOFS), in the VMM console, open the Fabric workspace. Expand Storage, and then click File Servers. In the File Servers, File Shares pane, note the name of the file server.  
6. Do not use the same folder name as an existing folder because you want to maintain a history of each patching update.  
7. Copy the update package to the folder that you created in the previous step.  
8. Unzip the package to the same folder location. To do this, right-click the zipped package, and then click Extract All. In the Extract Compressed (Zipped) Folders dialog box, accept the default location, and click Extract.  

### Step 3: Ensure that Group Policy does not block the mounting of USB virtual disks  
If there are firmware and driver updates in the P&U package, make sure that there are no Group Policy settings in place that block the mounting of a USB virtual disk on any of the physical nodes. These settings can block the installation of some drivers.  

As a domain administrator, on a computer that has the Group Policy Management Console (GPMC) installed, check the specified Group Policy settings at the following paths:  
* \Computer Configuration\Policies\Administrative Templates\System\Removable Storage Access  
Setting: All Removable Storage classes: Deny all access 
* \Computer Configuration\Policies\Administrative Templates\System\Device Installation\Device Installation Restrictions  
Setting: Prevent installation of removable devices  

If either of these policy settings are enabled for the nodes, you must disable the policy setting and wait for three hours before you install firmware and driver updates through the P&U framework.

## Update the computers  
Now that the patching environment is set up, you can start the patching process by running a Windows PowerShell script. This script does the following:  
1. Runs a health check to perform a basic validation of the rack to be updated.  
2. Orchestrates and installs the updates in the correct order.  
3. Runs a post-validation test and generates compliance reports.  

## To perform the patching process, do the following:

### Step 1: Run a health check and fix any discovered issues
As a best practice, we recommend that you first run a non-invasive, read-only health check. This ensures fundamental stamp health before you run the actual update.
1.	On the Console VM, make sure that you are logged on as the account that is a member of <Prefix>-Setup-Admins.  
2.	Open an elevated Windows PowerShell session (i.e. run as administrator).  
IMPORTANT: If you do not run the session as an administrator, P&U will fail.  
3.	Run the following command, where CPSPU Folder Name is the folder name that you used for the specific update package.  
\\'Prefix'\SFS\Share01\<CPSPU Folder Name>\PU\Framework\PatchingUpgrade\Invoke-PURun.ps1 –HealthCheckOnly -PUCredential (Get-Credential)  
4.	When prompted, enter the account credentials of the account that you are logged on as.  
5.	The Invoke-PURun script performs a one-time environment setup and may prompt you to restart Windows PowerShell on its first invocation, for example:  
PowerShell environment settings have changed. Please restart the PowerShell console before proceeding.  
If you see this message, close the current Windows PowerShell session, open a new elevated Windows PowerShell session, and repeat steps 2 through 4 to start the health check process.  
6.	After the health check runs, try to fix any discovered issues. Ideally, you should try to resolve all critical Operations Manager alerts before a patching run.   
7.	The health check also checks for running backup jobs or if the DPM agents on the DPM servers are in an enabled state. If this is the case, the health check output indicates that you must run the Set-DPMBackupMode script to cancel the jobs and disable the agents. To do this:  
a.	From an elevated Windows PowerShell session, run the following commands. Press Enter after each command.
cd \\<Prefix>SFS\Share01\<CPSPU Folder Name>\PU\Framework\PatchingUpgrade"
Import-Module .\PatchingUpgrade\DPM.psm1  
Set-DPMBackupMode -BackupMode Disable -Credential (Get-Credential)  
b.	When prompted, enter the account credentials of the account that you are logged on as.  

### Step 2: Apply the P&U update package
After you have resolved critical Operations Manager alerts and stopped any running backups, you can apply the update package. When you apply the updates, the P&U framework automatically runs a health check, and then applies the updates based on the behavior of the –ScomAlertAction parameter. 

The –ScomAlertAction parameter has the following possible values.
Parameter Value	Description 
Stop	The default behavior for a P&U run (and used when –ScomAlertAction is not specified). Runs all health checks, and then stops the P&U update run if there are critical Operations Manager alerts.  
Prompt	Runs all health checks. If critical Operations Manager alerts are discovered, asks if you want to continue with the update process.  
Continue	Runs all health checks. Outputs warning information if critical Operations Manager alerts are encountered, but continues with the update process.  

## To apply the update package:
1.	On the Console VM, make sure that you are logged on as the account that is a member of <Prefix>-Setup-Admins.  
2.	Open an elevated Windows PowerShell session (i.e. run as administrator).  
3.	To start the patching process by using the default behavior where –ScomAlertAction is set to "Stop", run the following command, where CPSPU Folder Name is the folder name that you used for the specific update package:
\\<Prefix>SFS\Share01\<CPSPU Folder Name>\PU\Framework\PatchingUpgrade\Invoke-PURun.ps1 -PUCredential (Get-Credential)
To change to "Prompt" or "Continue", specify the –ScomAlertAction parameter with the desired value, for example:
\\<Prefix>SFS\Share01\<CPSPU Folder Name>\PU\Framework\PatchingUpgrade\Invoke-PURun.ps1 -ScomAlertAction "Continue" -PUCredential (Get-Credential)  
4.	When prompted, enter the account credentials of the account that you are logged on as.  
5.	The patch and update process should begin, with verbose output of the progress. During the patching process, note the following:  
•	If you click inside the Windows PowerShell window during the patching process, the screen output will freeze, although the update process is still running. Press Enter to continue the scrolling of output.  
•	Updates of the physical cluster nodes may take a while. For example, a task that involves the compute cluster (CCL) or storage cluster (SCL) may take some time, and the output may not update for a while. You can use the following steps to view the progress of cluster updates in Failover Cluster Manager.  
a.	Open Failover Cluster Manager.  
b.	Connect to the cluster.   
•	In the navigation pane, right-click Failover Cluster Manager, and then click Connect to Cluster.  
•	In the Select Cluster dialog box, click Browse.  
•	Click the desired cluster, and then click OK two times.  
c.	In the navigation pane, right-click the cluster name, point to More Actions, and then click Cluster-Aware Updating.  
d.	In the ClusterName – Cluster-Aware Updating dialog box, click the Log of Updates in Progress tab to monitor what is happening.  
NOTE: After Cluster-Aware Updating (CAU) completes, you can click Generate a report on past Updating Runs to view details about what was installed through CAU.  
•	If you have the VMM console open, and it reconnects, patching of the VMM server may be in progress. This is expected behavior.   
6.	To monitor the progress, you can use the following methods:  
•	View the verbose output on the screen.  
•	View the P&U events in Event Viewer. You can find P&U events under Applications and Services Logs -> PUEventLog -> Operational.  
•	View the temp folder to retrieve logs with more details. To determine the temp folder, run the following command in Windows PowerShell:  
[System.IO.Path]::GetTempPath()  
The temp folder path will be something similar to this: C:\Users\username\AppData\Local\Temp\2\  
If the temp folder path includes a numbered folder, such as 2, 3, or 4, you will need to go up one folder level to the \Temp folder. If you browse in File Explorer, note that AppData is a hidden folder. You can type the folder path to get to it, for example:  
 
In the Temp folder, look for the file that is named PUProgressDetails.txt.   
•	View running jobs in the VMM console (in the Jobs workspace).  
7.	At the very end of the patching process, the Console VM will automatically restart (which closes the Windows PowerShell session). To verify that P&U successfully completed, look for the following event in Event Viewer (under Applications and Services Logs -> PUEventLog -> Operational) on the Console VM. You can search for CompletePU.  
 
8.	If you disabled DPM agents on the DPM servers earlier, do the following to restart any canceled jobs and enable the DPM agents:  
a.	On the Console VM, make sure that you are logged on as the account that is a member of <Prefix>-Setup-Admins.  
b.	Open an elevated Windows PowerShell session, and run the following commands. Press Enter after each command.  
cd "\\<Prefix>SFS\Share01\<CPSPU Folder Name>\PU\Framework\PatchingUpgrade"
Import-Module .\PatchingUpgrade\DPM.psm1  
Set-DPMBackupMode -BackupMode Enable -Credential (Get-Credential)  
c.	When prompted, enter the account credentials of the account that you are logged on as.  
 When the updates complete, compliance reports are generated at the following location:  
\\<Prefix>SFS\Share01\<CPSPU Folder Name>\PU\AggregatedLogs  
This folder contains all logs and compliance reports. The top-level folder is a named with a GUID. Sort by date modified to see the latest. You can open each subfolder to review the compliance report to verify what was installed.  

## Post-update clean up
After you have verified that patching has completed successfully, we recommend that you remove the account that you used for patching from the <Prefix>-Setup-Admins group. (If this is an active account that you use for CPS Standard administration, make sure it is a member of another group such as <Prefix>-Ops-Admins.)  
IMPORTANT: We recommend that you leave the latest update package in the Share01 share in case diagnostics or debugging is needed. Also, do not remove the artifacts that were created during patching, such as the log files.   

# Known Issues  
**Issue 1:** KBs fail to install on DPM instances.    
Cause:  DPM instances may have pending reboot required and antimalware could have been preventing the installation of a patch specific to Active Directory.      
Resolution:  Reboot the DPM instances one at a time.      

**Issue 2:**  Unable to load NewtonSoft.json.dll    
Cause:  When completing the P&U engine unloads loaded modules.  During a update run that may have failed, the modules were unloaded causing PowerShell to not attempt to reload the modules.    
Resolution:  Start a new PowerShell console.     

**Issue 3:** Unable to load or find combinedModule.psd1.  
Cause:  While the storage cluster is being updated, the infrastructure share may become unavailable for a brief moment while the share moves from one host to another.  The error occurs if P&U tries to access a file on the share.
Resolution:  Create a share for the P&U package and run P&U from the newly created share.  
1. Create a folder on the Console virtual machine called "PUShare".    
2. Right-click the folder and select Properties.  
3. On the Sharing tab, click Share.      
4. Add the "Prefix"-Setup-Admins group allowing Read/Write permissions.    
5. Use this share to run P&U.    
 
