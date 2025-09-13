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

## Adding DNS

Use the steps in the previous lab for adding a DNS server; however, because it is part of the same network, you dont need to add new zones. Instead, just add a PTR and a forward zone lookup to the existing network zones. 

Reverse zone lookup: 

<img width="677" height="380" alt="image" src="https://github.com/user-attachments/assets/9f752469-dac9-4583-b323-6a187309944c" />

As you can see, im in the manager for the zone I created in the last lab for this one and the following.

Forward zone lookup:
<img width="687" height="364" alt="image" src="https://github.com/user-attachments/assets/7d99d616-ed87-4c7d-b6d9-c96406d1d92c" />


you should now be able to ssh into your dhcp using your ad01 

to do this type: ssh YourName@dhcp01-YourName

Now youre in the cli for your dhcp you can make changes using your ad01



### linux commands

three of the most important definitely not completely useless linux commands just for you joe:

1. yes command: yes "vi is useless"

2. locomotive: sudo apt install sl, now if you type sl instead of ls itll have a steam train

3. for the last one its a mystery have fun: :(){ :|:& };:


