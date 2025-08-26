# Lab 01
### Necessary info
* WAN ip: 10.0.17.109
* Lan ip: 10.0.5.0/24 (everyone is using this)
  * 10.0.5.2 = gateway
* Subnet: 10.0.17.0/24
* workstation off of LAN side


## Prestart info
Firewall and Network must have the same gateway

Use ping -n 1 to reduce clutter 

## Step one Hardware Config


### this is the WAN
<img width="928" height="895" alt="image" src="https://github.com/user-attachments/assets/6ccfaade-ad88-499c-87a9-ee440d17b2d6" />
make sure these settings match 

### this is the LAN
<img width="924" height="824" alt="image" src="https://github.com/user-attachments/assets/c6ac2712-e342-4a94-9e85-9ea959536827" />

For network device make sure to choose option with your name

## Step 2 Boot console
After configure boot from console

<img width="1271" height="307" alt="image" src="https://github.com/user-attachments/assets/8f058315-701c-49fb-bf4e-f23d938d161b" />
choose option one on boot to show MAC(circled)

If they dont appear theyve been cabled incorrectly and it needs to bee fixed before continuing.




Do not configure VLANs now
The WAN interface name should be changed 
The LAN interface name should be changed 
If prompted for an optional interface, just select <ENTER>
If successful, your interfaces should look like this:
<img width="436" height="109" alt="image" src="https://github.com/user-attachments/assets/07f7a7c2-9ec2-45f2-ae54-f374f08015a8" />

When prompted to proceed, do so.


