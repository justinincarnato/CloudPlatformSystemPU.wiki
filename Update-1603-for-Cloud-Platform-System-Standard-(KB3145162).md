# Summary

Our new update 1603 for Cloud Platform System (CPS) Standard includes updates for Windows Server 2012 R2, System Center 2012 R2 and the Windows Azure Pack in addition to functionality that allows you to run a Health Check on the stamp before you do an update.  The list of updates is included at the bottom of the article.

# More Information

# Step 1:

# Known Issues  
**Issue 1: ** KBs fail to install on DPM instances.    
Cause:  DPM instances may have pending reboot required and antimalware could have been preventing the installation of a patch specific to Active Directory.      
Resolution:  Reboot the DPM instances one at a time.      

**Issue 2:**  Unable to load NewtonSoft.json.dll    
Cause:  When completing the P&U engine unloads loaded modules.  During a update run that may have failed, the modules were unloaded causing PowerShell to not attempt to reload the modules.    
Resolution:  Start a new PowerShell console.     

**Issue 3: ** Unable to load or find combinedModule.psd1.  
Cause:  While the storage cluster is being updated, the infrastructure share may become unavailable for a brief moment while the share moves from one host to another.  The error occurs if P&U tries to access a file on the share.
Resolution:  Create a share for the P&U package and run P&U from the newly created share.  
1. Create a folder on the Console virtual machine called "PUShare".    
2. Right-click the folder and select Properties.  
3. On the Sharing tab, click Share.      
4. Add the "Prefix"-Setup-Admins group allowing Read/Write permissions.    
5. Use this share to run P&U.    
 
