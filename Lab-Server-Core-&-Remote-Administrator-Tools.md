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



