## Expand the Partition and File System

SSH into the VM in which we have attached our disk.

## Expand the Partition

Run the “lsblk” command, we can see the disk size is increased.

![image](https://github.com/user-attachments/assets/5b8cd402-1e5e-4146-a0d6-e56d442d2b6f)
 
And we will also run “df -h”, we can see the logical volume is not increased,

![image](https://github.com/user-attachments/assets/7d89e8e8-3e63-4f50-9d3b-654f02191b65)
 
## Increase the partition to new size

We have to run below command to increase the size of partition

sudo growpart /dev/sdb 1

![image](https://github.com/user-attachments/assets/bf998b76-ac36-439a-b07d-930d747e5391)

Now we can run this command to check the size of partition,

sudo parted /dev/sdb print

Here, we can see the size of the partition is increased.

![image](https://github.com/user-attachments/assets/9acedefa-4d7f-4329-bbfa-ea404ef3d5d4)
 
Run “lsblk” command and check size of disk and partition

We can see the size of partition has increased.

![image](https://github.com/user-attachments/assets/bf124c13-f77c-407a-95ac-bf3f5cf56326)
 
Now, run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01),
lvdisplay -am /dev/mapper/vg_u01-lv_u01

The logical volume is still the same as before, it has not increased yet.

![image](https://github.com/user-attachments/assets/7bf532a3-4d4f-40fb-b397-edf31e44dfdd)
 
## Resize the Physical Volume

Now we have to resize the physical volume, run the below command.

pvresize /dev/sdb1

pvdisplay /dev/sdb1

![image](https://github.com/user-attachments/assets/94e1e0ee-02b7-4641-bac7-0f45255d6843)
 
we can check volume group allocated PE also, run the below command.
vgdisplay vg_u01

In below screenshot, we can see total PE,allocated PE and free PE

![image](https://github.com/user-attachments/assets/596768a9-4710-4908-9803-ca5a150c07aa)
 
As we can see below, Logical volume is still not increased

![image](https://github.com/user-attachments/assets/8e477520-20fa-4f1f-8cbe-d5e48f4cb158)

![image](https://github.com/user-attachments/assets/ef10648d-2060-4d97-8cc9-2f37e406a6d9)

## Extend the Logical Volume

Now we have to extend the logical volume, run the below command

lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01

![image](https://github.com/user-attachments/assets/1c30dcce-60fc-4ca7-ae6e-83d379c0da8d)
 
Now we can run “lsblk” and the logical volume is increased now,

![image](https://github.com/user-attachments/assets/ec3dbb6a-4be0-40d0-bc73-de9479dc6511)
 
But “df –h” still shows the old value,

![image](https://github.com/user-attachments/assets/75f01b98-8234-4272-bd93-d72b930a44b6)
 
The last step is to resize the file system to extended 50 GB with right file format, run the below command.

resize2fs /dev/mapper/vg_u01-lv_u01

![image](https://github.com/user-attachments/assets/4b3cdd01-4abd-4d58-9a2e-510a671c112a)

Finally, as shown in the screen below, running df -h confirms that the logical volume has been extended to the required size,

![image](https://github.com/user-attachments/assets/7a18d721-a910-4cdb-9068-d0d4302e5fc5)
