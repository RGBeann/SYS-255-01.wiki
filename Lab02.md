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

## DNS

Your DNS server now points to 127.0.0.1, and DNS queries not handled locally are forwarded to fw01, which will in turn forward them to its DNS Server.

<img width="467" height="311" alt="image" src="https://github.com/user-attachments/assets/b5ec5287-7986-47a8-856f-8d5d8bfb80df" />

## Adding a DNS Record

We will create a DNS record on our server so that anyone using ad01 as a DNS server can resolve the domain name fw01.yourname.local to 10.0.5.2. 

<img width="453" height="245" alt="image" src="https://github.com/user-attachments/assets/fd2ca4a8-ef44-449d-a4b4-d7eeac7275ec" />

## DNS Manager 

Server manager -> DNS on the left -> right click on name -> DNS manager half way down

<img width="451" height="146" alt="image" src="https://github.com/user-attachments/assets/b9066232-3806-46df-9371-d156f8c2632c" />

## Reverse DNS

reverse lookup zone -> new zone 

Enter net ID 10.0.5
<img width="308" height="246" alt="image" src="https://github.com/user-attachments/assets/7c1bccc2-5748-4893-b73e-a686a2e04168" />

Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying the check to the update PTR record check box, and re-applying fw01's properties.

<img width="298" height="342" alt="image" src="https://github.com/user-attachments/assets/751bf01f-5a48-4ea6-9699-eb81dddf615e" />

you can now see the new zone as show bellow:
<img width="474" height="248" alt="image" src="https://github.com/user-attachments/assets/833bdc14-cb4c-4ef9-822e-46b1b2c7b946" />


## Forward lookup zone 

name.local -> right click select new Host(A or AAAA)

then fill in as seen bellow:

<img width="292" height="329" alt="image" src="https://github.com/user-attachments/assets/b87840f6-7188-4505-9fd1-2c253b4a6547" />

Add a reference to fw01, go ahead and check "Create associated (PTR) record"


## Create Named Domain Users on ad01
### adm and non priv

We will create a named domain administrator account, as well as a named non-privileged user account.

1. Server Manager -> AD DS -> right click select Active Directory Users and Computers (as seen bellow)

<img width="473" height="194" alt="image" src="https://github.com/user-attachments/assets/309a9341-57f9-4fcd-bf4b-fbc847a348d3" />

2. users -> new -> user

3. Name this user first.lastname-adm

<img width="350" height="286" alt="image" src="https://github.com/user-attachments/assets/1c6b5f97-0e65-4b96-8eb8-d21950225aa8" />


4. Uncheck the user must change password on login

5. under users -> right click -> add to group see below for details to add

<img width="335" height="197" alt="image" src="https://github.com/user-attachments/assets/0b57536a-1f24-4841-b87b-5aa1e42ef340" />

6. Repeat the first four steps, but name it first.lastname, and dont make it a domain admin account, it will be a normal user.


## Preparing wks01 to Join the yourename.local

Set wks01's DNS to 10.0.5.5 (ad01's address), since our DNS has those 2 new A and PTR records created earlier. (below for instructions)

<img width="407" height="416" alt="image" src="https://github.com/user-attachments/assets/ee1b46a4-c206-4bc7-ba4a-e282930a98bf" />

located in the ethernet section in control panel or accessed through the network section of your settings

Now that you are using your new DNS server, we can attempt to ping by hostname.  The following screen shows that you should be able to do a reverse lookup to fw01's PTR record using nslookup.  You can also ping by a fully qualified hostname.  You cannot ping by the unqualified "fw01" hostname because we are not a domain-joined system yet, nor do we have a DNS suffix configured for yourname.local on wks01.

<img width="432" height="395" alt="image" src="https://github.com/user-attachments/assets/a31bb6d7-60c9-41c6-976b-0a6a62f4273d" />

to ping the domain itself:

<img width="311" height="173" alt="image" src="https://github.com/user-attachments/assets/eb12ea25-c2c0-4ce3-9ad8-e81c88033d6b" />

## Joining WKS01 to your new domain 

control panel -> system and security -> system -> system properties -> bottom computer name/domain changes 

Enter the DOMAIN adm sign-on that you made earlier


<img width="476" height="462" alt="image" src="https://github.com/user-attachments/assets/1bc23124-6cef-4985-a40f-4f815dbb36af" />


When done correctly, you should see this:

<img width="187" height="115" alt="image" src="https://github.com/user-attachments/assets/fc282dd6-3bc1-4d05-989a-3cb6c2505d68" />


 



