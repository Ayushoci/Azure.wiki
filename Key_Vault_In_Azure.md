## Creating a Key Vault

From the left-hand menu, select “All Services” then in the “Security” section , select Key Vault and click on Create.

![image](https://github.com/user-attachments/assets/f6175811-3bae-4631-bc93-7f8b69527ebc)
 
Fill in the required details and click on “Review+Create” and Create.

![image](https://github.com/user-attachments/assets/92627a4d-a2d4-4737-9263-a4fe5b130c73)
 
We can now see the Key Vault is created,

![image](https://github.com/user-attachments/assets/dde7fb9e-fe9a-48b4-8577-be0511a1215c)
 
## Create a Key in the Key Vault

In the Azure Portal, Go to “Key Vaults” and select the Key Vault. 

In the Key Vault settings, select “Keys” and click on “+Generate/Import”.

![image](https://github.com/user-attachments/assets/f904e6a4-e3e4-4fc5-8735-073b5d93e21d)

Fill the required details and click on “Create”.

![image](https://github.com/user-attachments/assets/683fb7ac-4235-4bf2-8fdb-3c3eb024ccfc)
 
We can see the key is created.

![image](https://github.com/user-attachments/assets/3ad4d847-4e4b-4fed-8a2c-4d908d14086a)
 
## Rotate the Key

In the Key Vault settings, select “Keys”, and select the key which we want to rotate.
Click on “New Version”.

![image](https://github.com/user-attachments/assets/3f4dd28d-e823-4608-9e9d-86c8c12e6f62)
 
Fill the required details and click on “Create”.

![image](https://github.com/user-attachments/assets/a1ab273d-d3bf-43e4-afd8-c672120bcd17)
 
We can now see the new key is created,

![image](https://github.com/user-attachments/assets/c28164a2-3f45-4946-81d7-76d303d062f5)
 
## Automate Key Rotation

We also have an option to automate this key rotation.

For this we have to go into key we want to rotate and click on “Rotation Policy”.

![image](https://github.com/user-attachments/assets/465b5613-e52f-4fa1-9b6e-3c5f7fa87669)
 
Select the rotation policy and “Enable” auto rotation.
 
![image](https://github.com/user-attachments/assets/3ff1de45-3e45-49c4-9fb1-59370ba6402a)

Click on Save and then the key will be automatically rotated as per the rotation policy.
