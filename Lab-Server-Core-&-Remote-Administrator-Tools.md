# Lab Server Core & Remote Administrator Tools
## Config of Net ID, DNS, and Hostname 
- MAKE SURE YOU'RE ON LAN. If you're on the WAN, then you will not be able to connect to the Domain. A sign of this is that when you look at your network settings, you'll have a public IP.
- Use the SCconfig option 8 to access the network settings. 
- Once in, enter your NIC of 1, and then enter your network info when you're prompted to do so. 
- The finished product should look like the following 

<img width="476" height="248" alt="image" src="https://github.com/user-attachments/assets/54ecb0a1-8a0d-4271-8174-fd483ef88095" />
The circled IP is the IP you'll enter; the one above it is the stock one.

- for DNS, select the second option, Set DNS server.
- Set the preferred DNS server as shown in the photo above.


To change your Hostname, return to the sconfig page and select option 2, computer name. then enter your desired hostname(fs01-firstName).

## Adding to your Domain

- Select option one and follow the prompts. Make sure you have the right credentials for your DOMAIN admin account to log in. 

- You'll receive a prompt to enter a domain name, which should be firstname.local
- then you'll enter the credentials of a domain admin
If successful, you'll get this page 

<img width="611" height="436" alt="image" src="https://github.com/user-attachments/assets/b8d28a00-4cd9-48ce-9aa4-5677efa93d8e" />

Now, when you log in next, hit ESC twice till you see an option for Other user, and you should see a page asking for a user and pwd youll log in using your Domain Admin account


## Use RSAT to manage fs01 and ad02

This section starts on the AD

first, we go to manager -> manage -> add roles and features 
,Then on the features page, we select the following:

<img width="326" height="286" alt="image" src="https://github.com/user-attachments/assets/50cf05dc-fa10-4c2a-adc3-108c33099c92" />

## adding fs01 to all servers 

- Right-click all servers and add servers

Type fs as the name and select fs01

<img width="328" height="251" alt="image" src="https://github.com/user-attachments/assets/421d9f10-1dd5-489b-8db3-f45c350a90ba" />

 Go to all servers, you should now see your AD and your FS 

<img width="610" height="223" alt="image" src="https://github.com/user-attachments/assets/289f75d1-e0a6-44ad-956d-c65b93ea6e15" />

Go to the AD users and computers tab under tools, and create a group named Sales-Users and add Alice to the new group.

## Use RSAT to add to FS01 and create a Sales Users share

- go to the FS add roles and features and under the features add the following 

<img width="368" height="364" alt="image" src="https://github.com/user-attachments/assets/fdd0a2a5-3baa-434b-811e-df857f360b9a" />

- switch back to the fs and run: netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes

- you should see the following if its successful 

<img width="476" height="108" alt="image" src="https://github.com/user-attachments/assets/11d798d2-21a2-4ced-82db-da781dd4fe8e" />

- Now from the file sharing tab on in the server manager on the AD right click fs and select the top option as seen:

<img width="394" height="323" alt="image" src="https://github.com/user-attachments/assets/ebce6214-e5b8-4d8f-a257-13682fde4c00" />

<img width="400" height="122" alt="image" src="https://github.com/user-attachments/assets/58f3853a-808d-4e98-9d51-634584dcef6f" />

## Create a file share on fs01 using server manager 

Go to the shares tab on the file sharing section of the server manager. Right-click on where it says ad01 and add a new one.

<img width="608" height="216" alt="image" src="https://github.com/user-attachments/assets/726d7ec5-17b6-4913-9eaa-205ee080234e" />

Do the following:
- SMB quick, click next
- select fs01 and leave select by volume selected, click next
- share name sales and take note of the local and remote paths and enter a description if you want 

<img width="365" height="269" alt="image" src="https://github.com/user-attachments/assets/731ec1d9-ac07-4d38-b663-2e73bf0ef1a0" />

- click on advanced permissions on the permissions tab, remove the existing group and add the Sales-Users group you made and give them Full Access. 

<img width="361" height="254" alt="image" src="https://github.com/user-attachments/assets/726e056b-5211-4248-a42a-5028eca1f3d8" />

continue with the rest as stock and create the file share 

## testing file share permissions 

from your wks log in as alice and run the following 

<img width="360" height="126" alt="image" src="https://github.com/user-attachments/assets/42266d35-05a2-4e23-a337-598e60493429" />

now switch to bob and try to access it

<img width="291" height="199" alt="image" src="https://github.com/user-attachments/assets/16790569-1279-40c0-a056-6e3028397ab1" />

Bob was denied access to the dir.

## Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group

1. Go to the editor for the share we made with fs01 and edit the permissions to be like the following photos 
- For errors regarding inherited permissions, see the bottom left of the perms page on AD to remove inherited perms.

<img width="550" height="374" alt="image" src="https://github.com/user-attachments/assets/e1551ef5-853a-4934-829e-2859b4e6e294" />

<img width="553" height="374" alt="image" src="https://github.com/user-attachments/assets/36b52e08-096d-4da5-ad3f-18e76d8336cd" />

2. for the first deliverable sign into Alice and run the two following commands in order:
- gpupdate /force
- gpresult /r /scope:user

3. for the second press windows + r and enter: \\FS01-FIRSTNAME\Sales

then open the txt file and screenshot
