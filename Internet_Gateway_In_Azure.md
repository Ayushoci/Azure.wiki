By default Azure Internet Gateway gets attached to VM, when we create a VM on a public subnet.
So if we want to allow any specific IP to access internet, we can follow the below steps.

## VNet

We have a VNet created on a Public Subnet

![image](https://github.com/user-attachments/assets/54bcc5db-bb93-460f-b796-1437ebfcfed1)
 
## Virtual Machine
 
![image](https://github.com/user-attachments/assets/d0b565de-9736-43ff-aa78-c99b48b563bc)

## Network Settings

Below are the default network settings

![image](https://github.com/user-attachments/assets/0b7747fd-b04b-440a-8f7d-badb277d8b38)
 
We can see we are able to ping google.com

![image](https://github.com/user-attachments/assets/be55de22-0235-4ad6-ab47-effa7faf8365)
 
It is because the access to internet is allowed due to default internet route being added by azure, as we can see below
 
![image](https://github.com/user-attachments/assets/08d08866-e98d-4407-a302-95e4f25b73db)

Now if we want to allow our VM to access internet from any specific IP, we have to overwrite this default route, for that we have to add below port rules in the VM’s Network Settings

1) Firstly we have to Deny Any Default Outbound rule, which will overwrite the default route.

![image](https://github.com/user-attachments/assets/902cfe11-55f1-4a84-8e44-06441b987225)
 
After adding this rule , we can see that now we are not able to ping google.com

![image](https://github.com/user-attachments/assets/9cbdff54-39d5-4d79-a2d2-6b180b415438)
 
2) Now we have to allow that specific IP from which we want the access to internet, add below rule.
 
![image](https://github.com/user-attachments/assets/7c78467a-cf37-43c0-989b-c8c7f040c7ad)

We have added the specific IP into the rule and now we can see we able to ping that specific IP

![image](https://github.com/user-attachments/assets/9d4fe686-0633-4eb6-849e-83f559f730ad)