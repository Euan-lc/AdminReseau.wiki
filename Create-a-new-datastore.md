# What

Create a new datastore
Add storage to the ESXi system database

# Why

If you require extra space for creating virtual machines you will need to make this space available by adding a datastore.

If you do not add additional storage to the ESXi system database, when creating a new virtual machine (Client) you will get an error message which will tell you:
"The specified disk size is greater than the quantity available in the database"
<details>
<summary>Illustration</summary>


</details>

# How

### Create a new datastore

* In the navigation menu, click "storage".
* Click "New datastore"
* Select "Create new VMFS datastore" then click "next"
* Specify the name of datastore and select virtuel storage device then click "Next"
* Click "Next" 
* Click "Save"

### Change capacity storage
* Search in the search bar in the upper right corner for "datastore1"
* Click “Increase Capacity”
* Select the type of creation then click "next"
* Select device then click "next"
* Select partitioning options then click "next"
* Click "finish"