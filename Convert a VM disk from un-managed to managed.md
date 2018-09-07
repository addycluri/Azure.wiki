
# Converting an Availability set from un-managed to managed
Relative to  managed Vs unmanaged disks, VM Availabilty sets (av-set) are also classified into managed Vs unmanaged based on the type of disks attached to the VM's in those av-sets. Reference [link](https://docs.microsoft.com/en-us/powershell/module/azurerm.compute/new-azurermavailabilityset?view=azurermps-6.8.1)

* Managed Availability set = All VM's in that av-set MUST have **managed disks only**
* unmanaged Avalability set = All VM's in that av-set MUST have **unmanaged disks only** (blob VHD)

The instructions in this wiki can be followed to help with the av-set conversion process using a powershell script called `Convert-AvSetUnManagedToManaged`. Upon successful completion, the disks attached the VM's will be converted from unmanaged to managed disks and the SKU for the av-set will be updated to managed/aligned as well **Please note that this process requires VM downtime somplan for it accordingly**

# Conversion Workflow
This script completes the disk conversion process and also recreates the VM with the latest converted disks as summarized below.

* Get the current VMObject
* Delete the current VM (does not destroy the current configuration and/or disks) to release the locks/Leases on the disks.
* disk conversion by creating a new managed disk configuration & object from blob.VHD
* update the VMObject with the new ManagedDiskId's / objects
* re-create the VM using VMobject  


# Execution Steps 
Follow the steps below to access `Convert-AvSetUnManagedToManaged` and execute the disk conversion process. 

* Goto my repo, download and import the Powershell Module locally using the instructions provided - [here](https://github.com/addycluri/Azure)

* Check the script details using `Get-Help Convert-AvSetUnManagedToManaged -Full` before proceeding.

* Open powershell and Login to your azure account using `Connect-AzureRmAccount -TenantId "GUID" -SubscriptionId "GUID"` (where the VMs with un-managed disks currently live)

* As a best practice, i always recommend to save the existing VM object to help with restoring it to the original configuration just in case there was any error encountered with the script. Update the $variables first and paste them into powershell. 
  * <$rgname = "your resource group name">
  * <$vmname = "your VM name">
  * Get the current VMobject using <$vmObject = Get-AzureRmVm -ResourceGroupName $rgname -Name $vmname>
  
* We have the entire VM configuration saved to $vmobject so, we can now proceed with the disk conversion process

* **Before you proceed, please ensure that all application owners & stakeholders are updated since the VM in question will have doowntime till the script  execution is completed**

* To start the disk conversion, in powershell execute `Convert-AvSetUnManagedToManaged -TenantId GUID -SubscriptionId GUID -VMName $vmname -ResourceGroupName $rgname -verbose`

* *For any reason if there is an error, you can restore the VM using `New-AzureRmVm -VM $vmobject -ResourceGroupName $vmobject.ResourceGroupName -Location $vmobject.Location`*