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


