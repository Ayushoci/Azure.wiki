## Create Resource Group

Create a Resource Group for the Application Gateway.

![image](https://github.com/user-attachments/assets/b81e3aeb-789a-435f-94f5-0c491b6f1d1e)
 
## Create Virtual Network

Create a Virtual Network for the Application Gateway.

![image](https://github.com/user-attachments/assets/954d40e5-219e-44f9-8740-a9fdae2718c7)
 
Now we also have to create two Subnets of Vnet

![image](https://github.com/user-attachments/assets/2ca9362c-080b-4350-b3b2-adc816b8916c)
 
## Create a Public IP Address

Create a Public IP for the Application Gateway.

![image](https://github.com/user-attachments/assets/9e0ddb6b-9664-4b27-ac33-c247b7aaabf0)
 
## Create Application Gateway

Now we have have to create the Application Gateway , Fill the Basic Part.

![image](https://github.com/user-attachments/assets/696ffe90-a43c-4107-ba85-93dd2f9ce571)
 
In the Frontends section, select the Public IP

![image](https://github.com/user-attachments/assets/d4f12360-bfaf-446a-b1a3-b73ed46fe2d6)
 
In the Backends section, Click on Add a Backend Pool

![image](https://github.com/user-attachments/assets/5233fea4-68c2-4480-92c6-e01964881869)
 
Fill the below details and click on Add

![image](https://github.com/user-attachments/assets/ce254775-8fae-43b7-9d53-59e200dcff61)
 
Now we can see the backend pool is Added.

![image](https://github.com/user-attachments/assets/830f734b-d97c-4098-8631-b39afce00a1f)
 
Click on Next, In the Configuration section, we will connect the frontends and backend pools

![image](https://github.com/user-attachments/assets/fb375ca7-3970-4890-aa25-91ead00ed89d)
 
Click on Add a routing role, Now In Listener section, fill the below details ,

![image](https://github.com/user-attachments/assets/620eb139-988d-43c7-9b08-59b27075812d)
 
And in Backend Targets section, select the Backend Target and for Backend Settings, click on Add new

![image](https://github.com/user-attachments/assets/8bdeba89-4035-4192-a8cb-ae4e336f107c)
 
Fill the below details in Backend settings,

![image](https://github.com/user-attachments/assets/1f0d148c-c57a-485b-9b31-9b4d29b46076)
 
Now we have added both the Listener and Backend Targets, Click on Add.

![image](https://github.com/user-attachments/assets/8ff45f1d-f603-432e-be1e-40f4d7c4a04a)
 
Now the Routing rule is added.

Click on Next , Review and Create.

![image](https://github.com/user-attachments/assets/f7e8d8bc-2262-4251-b53a-ef9ca1c6638b)
 
It will take 5 mins to get created, after that we can see the Application Gateway is created,

![image](https://github.com/user-attachments/assets/221d5dd9-8ab7-4515-a255-c4609a024004)
 
## Create a Virtual Machine

Create a Virtual Machine for the Application Gateway.

![image](https://github.com/user-attachments/assets/243f741e-1b6d-4877-a942-b184727cca2b)
 
After creating the VM, we need to follow the below steps :

1) Install and Enable httpd service in VM.
2) Create an index file (/var/www/html/index.html)
3) Enable firewalld service in VM.
4) Add port 80 in firewall.

## Add Backend server to Backend Pool

Go to the Application gateway we created, In the settings, click on Backend Pools.

![image](https://github.com/user-attachments/assets/d84590bc-9085-449c-b8fe-ce6a8153adfa)
 
Select the Backend Pool,

![image](https://github.com/user-attachments/assets/a7591deb-05d9-4454-bca9-e00ca1808faa) 

Select the Backend targets and click on save.

![image](https://github.com/user-attachments/assets/fb161eee-3823-4f51-932e-e1516a58ac55)
 
Now we will try to open the link - http://48.216.147.254/index.html
 
![image](https://github.com/user-attachments/assets/072debd0-883d-4349-aa18-5c0181d8b395)