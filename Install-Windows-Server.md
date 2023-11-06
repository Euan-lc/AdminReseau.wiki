# What
Create a Windows Server virtual machine
# How

* Click "virtual machines" in the navigation tab
* Click "create / register VM"
* Select "Create a new virtual machine", Click "next"
* Specify the name, the guest os family and the version, Click "next"
* Select "Data store", Click "next"
* Specify the following parameters:
	* CPU -> 2 cores
	* RAM -> 2GB RAM 
	* Hard disk -> 50GB
	* SCSI controller 0 -> `LSI Logic SAS` 
	* Network adapter 1 -> Adapter type -> E1000
* Click on "Finish