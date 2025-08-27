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
If prompted for an optional interface, just select ENTER
If successful, your interfaces should look like this:
<img width="436" height="109" alt="image" src="https://github.com/user-attachments/assets/07f7a7c2-9ec2-45f2-ae54-f374f08015a8" />
select y to procede
## step two: Set interface IP

*  Select 2 to Set interface IP Address
   * Select 1 to pick the WAN interface
   * Do not use DHCP for the WAN IPv4 address
   * Enter your Assigned WAN IP 10.0.17.109/24
   * For the WAN, your upstream gateway is 10.0.17.2
   * Use the gateway as your IPv4 name server as well
   * We will not be using IPv6, respond no when asked about DHCP.
   * Press ENTER to bypass IPv6 configuration
   * Do not enable DHCP server on WAN
   * When asked about HTTP for the GUI, respond no (we want to use secure https)


* Select 2 again to configure the other Interface's IP Address
  * Select 2 to pick the LAN interface
  * We are not using DHCP
  * Your LAN IP Address is 10.0.5.2/24
  * You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press ENTER
  * No DHCPv6
  * Press ENTER to bypass IPv6 configuration
  * Do not enable a LAN DHCP Server
  * Do not revert to HTTP

### Windows Client - wks01

To set LAN open hardware select net0 and select the matching LAN as fw01
see photo:
<img width="1269" height="628" alt="image" src="https://github.com/user-attachments/assets/d9d0bff0-c3cb-4874-936b-9bd06ee0476b" />

* start wks01 
* reset password from default Champuser credentials


* Open File Explorer
* Right-click on “This PC”
* Click “Properties”
* Click on “Change Settings” (mid right side)
* Click “Change” next to “To rename this computer…”
* Then type: wks01-yourfirstname
* Check “firstname” to your real first name.

check that it was completed 
<img width="711" height="378" alt="image" src="https://github.com/user-attachments/assets/cef70fbe-5cb3-426c-b5fc-6cdf2a8ec76a" />


ensure that the network settings match the following 
<img width="361" height="412" alt="image" src="https://github.com/user-attachments/assets/a767331f-d8a2-41d0-b0ba-ae5c384e453a" />


to reach this window 

1. Press Windows key + I to open Settings.

2. Go to Network & Internet → Select Status (or Wi-Fi/Ethernet depending on your connection).

3. Click Change adapter options (it opens the same Network Connections window as above).

4. Right-click your network adapter → Properties.

5. Highlight Internet Protocol Version 4 (TCP/IPv4) and click Properties.

### fw01 gui configuration

1. enter the ip 10.0.5.2 into a browser to access the gui for the firewall 

2. then use the same sign iun for the PFsense console the defualt password and login are in the default login doc on canvas(user: admin pwd: pfsense)

Once in Pfsense complete the following

Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN

* System Wizard: General Information
  * Hostname: fw1-yourfirstname
  * Domain: yourfirstname.local
  * Primary DNS: 8.8.8.8
* System Wizard:  Configure WAN Interface
  * RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
 * System / User Manager:  Set Root Password
   * Up to you. If you set it, then you need to remember it!

### first deliverable

Deliverable 1:  Screenshot showing a successful ping from fw01 to champlain.edu:  Select 8 to get a shell, and then execute the ping shown below.  Type exit to leave the command shell.

Deliverable should look like this:
<img width="1000" height="558" alt="image" src="https://github.com/user-attachments/assets/adec0e70-e04c-48be-8a8d-9e8dfe81d1e3" />

if the workstation and firewall crash and will not load run poxmox through an incognito tab in viewportal and it should work 

see below for error:
<img width="1623" height="629" alt="image" src="https://github.com/user-attachments/assets/73585690-ce64-4275-a4f4-5261acf4bf80" />


### Second Deliverable

On wks01, figure out how to invoke powershell and provide a screenshot similar to the one below showing the output of the following commands:  whoami, hostname, ping -n 1 google.com and ipconfig

should look something like the following:
<img width="624" height="513" alt="image" src="https://github.com/user-attachments/assets/c33b6000-099b-48f6-9e3d-ca11865e5bfb" />


### Third deliverable

accessing the internet through the workstation VM
access champlain.edu using the chrome browser in the workstation

see bellow for deliverable submission
<img width="1112" height="304" alt="image" src="https://github.com/user-attachments/assets/1fc399fe-326e-45ad-aac8-fb0291b78bca" />


### Fourth Deliverable

tracing the hops from the workstation to champlain.edu
1. open powershell
2. enter tracert champlain.edu
should look something like bellow

<img width="628" height="246" alt="image" src="https://github.com/user-attachments/assets/fbb27e4d-cd15-4881-a933-82f4a661fa81" />






 
