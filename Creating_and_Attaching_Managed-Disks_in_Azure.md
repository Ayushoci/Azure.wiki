# Create and Attach a Block Volume in Azure

## Create a Managed Disk
In the left-hand menu, select “Create a resource” and search for “Managed Disk”, select it and click “Create”.

![image](https://github.com/user-attachments/assets/c690e1b2-299e-4318-b418-6e911a1e54fc)

 
Fill the required details, select the same region as our VM and specify the size of the disk. 
Click on “Review + create” and the “Create”.

![image](https://github.com/user-attachments/assets/ade37472-f1f0-4608-a2ac-4a34a2ba87de)
 
## Attach the Managed Disk to the VM

Go to the VM and in the VM’s overview page, click on “Disks” in the left-hand menu, click on “Attach existing disks”, select the disk ad click on Apply.

![image](https://github.com/user-attachments/assets/6a5dafa5-339c-434b-a128-496571100a0e)

After that the disk will be attached to the VM.

## Reflecting the Block Volume in server

### Create a new partition

![image](https://github.com/user-attachments/assets/a293e3eb-4a4c-4d84-873b-f77a744a5e24)

Type “n” to create a new partition,

![image](https://github.com/user-attachments/assets/e9244e2b-0e92-4b5d-9201-839906099dd2)

### Create a Physical Volume

“sudo pvcreate /dev/sdc1”
“sudo pvdisplay /dev/sdc1”

![image](https://github.com/user-attachments/assets/ef756b56-40b1-4d30-928d-9c9ec0f691ad)

### Create a Volume Group

“sudo vgcreate vg_u01 /dev/sdc1”
sudo vgdisplay vg_u01

![image](https://github.com/user-attachments/assets/a84a8527-3ab3-48c8-92b3-508fb1a64e54)
 
### Create a logical volume and map it to our volume group

“sudo lvcreate -l 12799 -n lv_u01 vg_u01”
“sudo ls -l /dev/mapper/vg_u01-lv_u01”

![image](https://github.com/user-attachments/assets/0829c8a8-3091-4ec3-964a-452e9b0335b4)
 
Logical volume is created inside our volume group .

### Format this logical volume using a file system

“sudo mkfs.ext4 /dev/mapper/vg_u01-lv_u01”
 
![image](https://github.com/user-attachments/assets/283f970f-cfb3-4b56-b074-24751aee832b)

### Create a Directory and mount the logical volume

“sudo mkdir /u01”
“sudo mount -t ext4  /dev/mapper/vg_u01-lv_u01  /u01”

![image](https://github.com/user-attachments/assets/070b1b70-3ee1-4273-84bb-574821ee4145)

![image](https://github.com/user-attachments/assets/3001a253-8da1-4816-a31c-a35f58cca89c) 
 
### Mount this volume permanently in /etc/fstab or else after server reboot this volume will be removed.

“/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2”

![image](https://github.com/user-attachments/assets/a5404f85-c174-4fc8-940e-f2d578a3c84c)
 
After adding this line in /etc/fstab, we have to run mount –a command.

![image](https://github.com/user-attachments/assets/d8f49792-f894-42d4-b80a-e0bd84dbfd40)
 
After rebooting the server also we can see the disk attached.

![image](https://github.com/user-attachments/assets/6c089c79-f156-4b0b-8554-40c2b62aec65)

 



