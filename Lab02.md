# AD DS and DNS

- make sure that the LAN is set correctly 
<img width="641" height="218" alt="image" src="https://github.com/user-attachments/assets/c11c81bb-cf22-4dd7-92d5-128a8827d59b" />

## Host and network config

1. open server manager -> Local Server -> ethernet and set the following: 
- IP Address:  10.0.5.5
- Netmask: 255.255.255.0
- Gateway 10.0.5.2 
- DNS 10.0.5.2
- Time should be set to UTC-5:00 Eastern Time (US & Canada)
- Computer name:  ad01-yourname (make sure you get this right). 

## Networking check 
<img width="698" height="356" alt="image" src="https://github.com/user-attachments/assets/ddfc011e-dcec-4b39-b0d6-ad7d296b2bfe" />

## Installing ADDS Role 

1. Server manager -> top right manage -> add roles and features 
2. Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain
3. Add roles and features wizard
<img width="467" height="331" alt="image" src="https://github.com/user-attachments/assets/a4878632-e88a-49af-b5f8-9d021f9a8a72" />
4. Choose the restart destination server option, and select yes on the confirmation dialog. 
<img width="397" height="132" alt="image" src="https://github.com/user-attachments/assets/d282c3b8-3b8f-43bc-98b0-a6ef20c2fbbe" />
This download can take some time 

## Promotion 

1. Select the link to Promote this server to a domain controller.  Make absolutely sure you have set the hostname before moving forward with promoting this system. 
2. Name this forest firstname.local.

<img width="488" height="218" alt="image" src="https://github.com/user-attachments/assets/26caa5b1-ad05-433a-a8b7-2cdce890c05d" />

3. Add a DSRM password.

## DNS error

There will be a DNS error at the top of your screen because it's not a high-level domain; it's local. We will leave it.

After the reboot, we will log in with your Domain admin account as opposed to the local admin account.


 



