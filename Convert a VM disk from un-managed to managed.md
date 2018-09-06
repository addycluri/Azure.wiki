
# Converting an unmanaged disk (blob vhd)  to a managed disk
There can be many situations where you are required to convert a disk attached to a VM from un-managed-->managed. Some of the common reasons being:

* Convert back to a managed disk post a disk/VM migration. Explained [here](https://github.com/addycluri/Azure/wiki/Migrate-VMs-with-Managed-Disks-to-another-Azure-subscription)
* General upgrade of the disks (managed disks being the latest and recommended model)

This wiki particularly focuses on such a conversion process using a powershell script called `Convert-UnManagedDiskToManaged`. Upon successful completion, the disks attached to the VM will be converted to managed disks and the VM restored. **Please note that this process requires VM downtime somplan for it accordingly**

# Conversion Workflow
Unlike the generic steps, this script completes the disk conversion process and also recreates the VM with the latest converted disks in the same workflow which is summarized below.

* Get the current VMObject
* Delete the current VM (does not destroy the current configuration and/or disks) to release the locks/Leases on the disks.
* disk conversion by creating a new managed disk configuration & object from blob.VHD
* update the VMObject with the new ManagedDiskId's / objects
* re-create the VM using VMobject  


# Steps for disk conversion 
Follow the steps below to access `Convert-UnManagedDiskToManaged` and execute the disk conversion process. 

* Goto my repo, download and import the Powershell Module locally using the instructions provided - [here](https://github.com/addycluri/Azure)

* Check the script details using `Get-Help Convert-UnManagedDiskToManaged -Full` before proceeding.

* Open powershell and Login to your azure account using `Connect-AzureRmAccount -TenantId "GUID" -SubscriptionId "GUID"` (where the VMs with un-managed disks currently live)

* As a best practice, i always recommend to save the existing VM object to help with restoring it to the original configuration just in case there was any error encountered with the script. Update the $variables first and paste them into powershell. 
  * <$rgname = "your resource group name">
  * <$vmname = "your VM name">
  * Get the current VMobject using <$vmObject = Get-AzureRmVm -ResourceGroupName $rgname -Name $vmname>
  
* We have the entire VM configuration saved to $vmobject so, we can now proceed with the disk conversion process

* **Before you proceed, please ensure that all application owners & stakeholders are updated since the VM in question will have doowntime till the script  execution is completed**

* To start the disk conversion, in powershell execute `Convert-UnManagedDiskToManaged -TenantId GUID -SubscriptionId GUID -VMName $vmname -ResourceGroupName $rgname -verbose`

* *For any reason if there is an error, you can restore the VM using `New-AzureRmVm -VM $vmobject -ResourceGroupName $vmobject.ResourceGroupName -Location $vmobject.Location`*