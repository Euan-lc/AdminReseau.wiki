# What

Add storage to the ESXi system database

# Why

_If you require extra space for creating virtual machines you will need to make this space available by adding a datastore._

If you do not add additional storage to the ESXi system database, when creating a new virtual machine (Client) you will get an error message which will tell you:
"The specified disk size is greater than the quantity available in the database"
<details>
<summary>Illustration</summary>


</details>

# How

* Search in the search bar in the upper right corner for "datastore1"
* Click “Increase Capacity”
* Select the type of creation
* Click "next"
* Select device
* Click "next"
* Select partitioning options
* Click "next"
* Click "finish"