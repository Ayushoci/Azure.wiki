## Scenario 1 : Reaching to any specific IP of Google

By default Azure Internet Gateway gets attached to VM, when we create a VM on a public subnet.

So if we want to allow any specific IP to access internet, we can follow the below steps.

### VNet

We have a VNet created on a Public Subnet

![image](https://github.com/user-attachments/assets/dc08e1c2-6cf1-4b81-8fe3-eb29dd09e2d6)
 
### Virtual Machine

![image](https://github.com/user-attachments/assets/b35d4e83-44ab-4337-9a3a-55b2a53188d9)

### Network Settings

Below are the default network settings

![image](https://github.com/user-attachments/assets/47359b55-2fce-4abc-8a3c-e642b61c8943)
 
We can see we are able to ping all the IP’s of google.com

![image](https://github.com/user-attachments/assets/42bbc971-a617-43b4-a3c7-e515df34a68e)
 
It is because the access to internet is allowed due to default internet route being added by azure, as we can see below
 
![image](https://github.com/user-attachments/assets/087c9150-124d-4430-8fb3-383525e41243)

Now if we want to allow our VM to access any specific IP of google, we have to overwrite this default route, for that we have to add below port rules in the VM’s Network Settings

1) Firstly we have to Deny Any Default Outbound rule, which will overwrite the default route 

![image](https://github.com/user-attachments/assets/da6df98a-f2ae-4e5a-9a75-ff2cbbefc1ec)
 
After adding this rule, we can see that now we are not able to ping google.com

![image](https://github.com/user-attachments/assets/4e721e52-5009-4f22-b848-dfdf4b9b62cd)
 
2) Now we have to allow this specific IP of google from which we want the access to internet, add below rule.
 
![image](https://github.com/user-attachments/assets/146d61c6-fdba-4582-ab78-05a398d3e283)

We have added the specific IP of google into the rule and now we can see we able to ping that specific IP

![image](https://github.com/user-attachments/assets/847d3090-f1d4-47e5-8cc4-4b7246ca0059)
 
## Scenario 2: Reaching to VM from Personal Laptop Only

For connecting to the VM from only our personal laptop , then we have to add a rule and give the source to our IP only.

Now we can only connect to VM through our personal laptop only.

![image](https://github.com/user-attachments/assets/732e2516-b316-49fa-ba88-5767f826dc80)
 
