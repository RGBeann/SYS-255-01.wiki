# Lab 4 | DHCP

## disable IE Enhanced security configuration 
- on ad01 go to server manager -> local server
- in the properties find IE Enhanced Security Configuration
- should look like below:

<img width="197" height="210" alt="image" src="https://github.com/user-attachments/assets/2c50453e-b6e4-44b8-93e6-2af714033d97" />

## install Putty on AD01

Use the following line of code for installation: curl.exe -L "https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.83-installer.msi" -o C:\Tools\putty-installer.msi

- then to install run: msiexec /i C:\Tools\putty-installer.msi

- Once it's installed, configure 

<img width="215" height="211" alt="image" src="https://github.com/user-attachments/assets/66820c54-22cf-4ed9-9e56-341b1cfc3c11" />

- Enter the information and hit save to save it 

- hit open and enter your login to SSH into the DHCP server CLI

## install DHCP Service 

- open the putty to DHCP01 

- run sudo dnf install -y dhcp-server


## configuring DHCP servers

1. Copy the directory and then open a vi in it(shown below)

<img width="314" height="21" alt="image" src="https://github.com/user-attachments/assets/c7ea6c03-7ef7-4a73-b598-a5d7cb757a63" />


2. enter the following exactly only changing the domain name to personal 

<img width="308" height="191" alt="image" src="https://github.com/user-attachments/assets/5297b119-d8f1-4607-91e8-b566ff4c1e49" />

3. Use cat of the file path used for the cd and vi to check when done should look something like below:

<img width="470" height="120" alt="image" src="https://github.com/user-attachments/assets/587cffbf-0418-4bb9-99e3-1750b03f60ed" />

## Configuring the Firewall to allow incoming DHCP requests

1. Use systemctl enable dhcpd to turn on the DHCP. However, as my last four hours, it will not work until you allow it through the firewall

2. Make sure to use the permanent syntax so the changes are saved 

3. The commands in the photo below will show the commands needed to edit the firewall


<img width="631" height="224" alt="image" src="https://github.com/user-attachments/assets/4c5ffcdd-76eb-4e6b-87d8-bd461e4e1eeb" />


4. now exit back to normal user using exit to leave root user

## Windows 10 DHCP Client

1. 

