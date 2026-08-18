# PRESERVATION HOLD LIBRARY UNABLE TO DELETE.

**Environment:** M365 tenant, 1 user, Cloud Setup
**Tools used:**  PowerShell, PnP

## Situation
A user was unable to upload or modify files on his OneDrive.

## Diagnosis
I checked his licensing status and storage metrics.
His license was fine; however, the storage metrics did not align with the files in the document library.
This led me to suspect a possible retention hold on the OneDrive account.
We then checked Microsoft Purview for an org-wide hold and saw that an org-wide retention policy was in place, preventing items from being hard-deleted.
When we reviewed the account's storage metrics, we found a preservation hold on his account that retained deleted files and prevented them from being hard-deleted.


## Resolution
We first excluded the user from the org-wide scope of the policy, waited for a few minutes, and carried out the following steps to remove the preservation hold library folder for the user.
 
#Config Variables
$SiteURL = "https://domain-my.sharepoint.com/personal/user_domain_com"
$LibraryName ="Preservation Hold Library"
  
#Connect to PnP Online
Connect-PnPOnline -Url $SiteURL -Interactive
 
#Get the Library
$Library = Get-PnPList -Identity $LibraryName
       
#Check if document Library exist
If($Library -ne $Null)
{
    #Set Allow Deletion Property to True
    $Library.AllowDeletion = $True
    $Library.Update()
    Invoke-PnPQuery
 
    #powershell to remove document library
    Remove-PnPList -Identity $LibraryName -Force -recycle
    Write-host -f Green "Preservation Hold Library Deleted Successfully!"
}
Else
{
    Write-host -f Yellow "Could not find Preservation Hold Library!"
}


## Outcome
The Preservation Hold Library was removed according to the customer's consent.
After this was removed, the user could now upload and modify files on his OneDrive account.


