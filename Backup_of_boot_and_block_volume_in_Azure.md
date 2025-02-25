# Backup of boot and block volume in Azure

## Create a Recovery Services Vault
Search for “Recovery Services Vault” and select it.

![image](https://github.com/user-attachments/assets/47964b46-0f55-4769-8059-ab4cc37f1df7)
 
Click on create to create a new vault.

![image](https://github.com/user-attachments/assets/33e44806-48dd-4174-9de6-3df099a78b79)
 
Fill the required details and create the vault.

![image](https://github.com/user-attachments/assets/856e64f7-7e87-4184-8a43-9ea3ac758476)
 
# Configure Backup

Once the vault is created, go to the vault and click on Backup.

![image](https://github.com/user-attachments/assets/c0febaa0-10fd-4de3-990e-2a67c5d4051a)
 
In the “Backup Goal” section, select the below options and click on Backup.

![image](https://github.com/user-attachments/assets/a9f6dada-47d5-4e8a-a44a-4f0dc89c596c)
 
# Select the VM to Backup

Select the “Policy sub type”
 
![image](https://github.com/user-attachments/assets/c5cb7371-5bdf-4fc0-b348-f3d1ae4018b1)

In the “Virtual Machines” section, Select the VM we want to back up and click Ok.

![image](https://github.com/user-attachments/assets/87cebab7-4e14-4aa2-b9f7-6462c5aa33a4)
 
# Enable Backup

After selecting the VM, click on “Enable Backup”.

![image](https://github.com/user-attachments/assets/8028aae1-013d-45a7-9cfa-25a002d7684d)
 
# Trigger Backup

Go to the “Recovery Services Vault”, select the vault and under “Protected items” select “Backup items”.

![image](https://github.com/user-attachments/assets/0d30abf9-138e-4c64-9a65-28629da15265)
 
Select “Azure Virtual Machine”

![image](https://github.com/user-attachments/assets/a71d88fc-840b-4d58-bb5d-51d263949008)
 
Select the VM we want to backup, click on three dots and click on “Backup now”.

![image](https://github.com/user-attachments/assets/7bd113a5-8ac8-42b8-b35f-aed577458257) 

