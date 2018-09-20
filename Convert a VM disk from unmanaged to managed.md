
There can be many situations where you are required to convert a disk attached to a VM from unManaged-->managed. Some of the common reasons being:

* Restore a VM post migrating to another ssubscription another Azure subscription. Explained [here](https://github.com/addycluri/Azure/wiki/Migrate-VMs-with-Managed-Disks-to-another-Azure-subscription)
* General upgrade as managed disks are the recommended storage for IaaS VM's

This wiki particularly focuses on such a conversion process using an Azure powershell cmdlet called `ConvertTo-AzureRmVMManagedDisk` whose usage instructions are prroovided [here](https://docs.microsoft.com/en-us/powershell/module/azurerm.compute/convertto-azurermvmmanageddisk?view=azurermps-6.8.1). Upon successful completion, the unmanaged disks attached to the VM will be converted to managed disks and the VM restored. **Please note that this process requires VM downtime so plan for it accordingly**