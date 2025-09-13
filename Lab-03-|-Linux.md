# Linux

- Make sure to wire dhcp01 on the LAN before starting this section. 

<img width="899" height="491" alt="image" src="https://github.com/user-attachments/assets/0f0efec9-6ba0-4264-937e-5b8f0b54d9d6" />


- see video for configuration of the network: https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?usp=sharing 

- Login using the default credentials for root it wont work otherwise. default passwords for root dont work so you will have to use champ user account and run sudo passwd root to change it 

- then use nmtui to open network config(see photo):
<img width="935" height="520" alt="image" src="https://github.com/user-attachments/assets/c991be48-a0e7-49f7-8a30-9ec5eb21d625" />

- Add a named user: sudo useradd -m YourFirstName && sudo passwd YourFirstName
  - If you need to change your password, run: sudo AccountName passwd
- then add to adm group wheel: sudo usermod -aG wheel YourFirstName


If youve networked this correctly it should be able to see the other devices(firewall, Active Directory) on your LAN.



