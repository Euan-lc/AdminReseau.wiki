# What

Add storage to the ESXi system database

# Why

If you do not add additional storage to the ESXi system database, when creating a new virtual machine (Client) you will get an error message which will tell you:
"The specified disk size is greater than the quantity available in the database"
<details>
<summary>Illustration</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/50329d86-3788-41b6-a129-cf30bd7cad3b)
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