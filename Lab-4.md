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

1. go to ethernet -> properties -> IPv4 properties -> set to automatic through dhcp

<img width="631" height="480" alt="image" src="https://github.com/user-attachments/assets/b3f74f09-9b9e-4466-9232-bcbbd47acfc8" />

2. then run ipconfig /all in PowerShell you should see the DHCP server 10.0.5.3 if everything was done right

<img width="605" height="486" alt="image" src="https://github.com/user-attachments/assets/2593d207-7956-404b-b4bf-54fb347242cd" />


In order to see the DHCP requests from wks01 run: sudo cat /var/log/messages | grep -i wks01-bran

<img width="706" height="64" alt="image" src="https://github.com/user-attachments/assets/636900e2-2eee-481e-9706-ea471c5f386e" />

## changing lease times

1. in order to change the lease times on the dhcp open the vi: vi /etc/dhcp/dhcpd.conf 

2. under the configuration of the dhcp add a default-lease-time and max-lease-time with the amounts in minutes 

<img width="724" height="517" alt="image" src="https://github.com/user-attachments/assets/5e186e3c-3e7f-407a-ae93-55a01919ca18" />

3. save and quit: wq

## More research on DHCp and Wireshark

1. DORA 
<img width="139" height="52" alt="image" src="https://github.com/user-attachments/assets/423245c1-cfa1-4bcc-a775-f57353197e06" />


