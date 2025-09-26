# Lab AD-DS / Group Policy

## OU structure Creation 

1. Open AD -> server manager -> tools -> AD Users and Computers

<img width="1018" height="756" alt="image" src="https://github.com/user-attachments/assets/d255b1b8-7c9e-439b-bf29-c7e08f9a8d27" />

2. We will create the Organizational Unit (OU) SYS255 inside this we will make more specialized OUs for users and groups.

3. to create a new OU right click on your network AD then select new and Organization Unit

<img width="743" height="512" alt="image" src="https://github.com/user-attachments/assets/edef8ca0-fbda-464d-a634-9905b5b224a2" />

4. you will then right click on your SYS255 OU and select organization Unit again to create your child OUs Accounts, Computers, Groups inside SYS255.

<img width="750" height="553" alt="image" src="https://github.com/user-attachments/assets/555dc2a3-3966-4daf-bd62-3db8dfc92a73" />

- your finished product should look like this: 

<img width="742" height="520" alt="image" src="https://github.com/user-attachments/assets/86355fd7-a877-415c-9b7c-34af259ee1ad" />

## Adding Users

1. right click on accounts and go to new and users

2. follow the instructions enter the logon user name and the name of the accountholder then next

<img width="448" height="375" alt="image" src="https://github.com/user-attachments/assets/1f0720d5-a8fb-405b-bbad-809edb76fd6a" />


3. enter the password and be sure to uncheck password change at next logon to avoid any hassle.

<img width="435" height="371" alt="image" src="https://github.com/user-attachments/assets/9ad2acf7-7ee0-4701-82ed-f4fddc1a3531" />

4. Repeat this for all the accounts that you need to add

when youre finished it should look like this:

<img width="750" height="521" alt="image" src="https://github.com/user-attachments/assets/0d01f065-9016-44aa-9b65-e9b8891034f8" />

to add a computer to the group drag it from where it is and drop it in the newly made OU

<img width="1108" height="785" alt="image" src="https://github.com/user-attachments/assets/c52270f0-dcfd-4590-8f27-755f9885054e" />

now in order to implement RBAC add a group and for this we will only add Bob and Alice and leave charlie out. Meaning Charlie wont have the access that Alice and Bob have. 

To add a group right click on the the groups folder we made in SYS255 -> new -> group

then fill out the information prompted. 

<img width="641" height="554" alt="image" src="https://github.com/user-attachments/assets/3767cf49-cfac-46c4-ba07-ebb7b851789f" />

to add new members right click on the new group -> properties -> top bar select members -> add

Then enter the name of the member you want to add.

<img width="1114" height="784" alt="image" src="https://github.com/user-attachments/assets/57d341ce-1531-424c-9f2d-cb5b4f7305c8" />

If you get this error check in the user tab to make sure youve spelled the name correctly or that you did add the user youre trying to add to the group.

<img width="741" height="608" alt="image" src="https://github.com/user-attachments/assets/e109e948-00a1-4840-ba39-62861822bb37" />


## Group Policy 

To set group policy go to tools and select group policy management 

<img width="636" height="703" alt="image" src="https://github.com/user-attachments/assets/c03750a9-2a21-4fcd-ba28-1f3830a26472" />


In your user policy you should have a default domain policy 

<img width="1114" height="787" alt="image" src="https://github.com/user-attachments/assets/3043744b-b66a-406f-a649-b9b33435ca30" />

## Creating a user policy

- right click on SYS255 and select create new GPO dont select the New OU option we already have an OU

<img width="754" height="794" alt="image" src="https://github.com/user-attachments/assets/50309269-8fc6-42ff-8446-ff453a536910" />

-Enter a name, if it exits you out double click accept the popup and it will open a window

1. we add the custom-desktop group to it 
- click add 
- enter the name of the group, in this case custom-desktop

<img width="1103" height="771" alt="image" src="https://github.com/user-attachments/assets/fb4ec6f0-4bf8-4289-8652-b5351f3966c3" />

2. next we remove the other group, authenticated users 

- click on it and press remove 
- this is to make sure that only our group has the permissions of this policy 
- two popups should show up select ok on both

3. Now we add Domain computers

- same as the group click add then enter the name 

<img width="678" height="367" alt="image" src="https://github.com/user-attachments/assets/391ed015-db75-4a88-bfbf-05521a42eed4" />


4. setting the policy 

- go to delegation tab -> advanced 

- make sure read is checked allow and apply group policy is denied 

- this is being set on Domain Computers 

<img width="534" height="654" alt="image" src="https://github.com/user-attachments/assets/17a31416-93b7-4d67-bd6f-204eb24e5943" />

- select ok and ok the popup

- now that weve set who its for we can set what it does 
- right click SYS255 on the left of the Group management policy window and select edit

<img width="1110" height="769" alt="image" src="https://github.com/user-attachments/assets/88dc5c35-9123-47d8-be09-52fba7cdad89" />


remember computer settings are set when the machine is turned on but user settings only take affect when the user they apply to logs in. 

## Nuking the Recycling bin

we are going to nuke the recycling bin on a group so it will no longer show up when they log in. But because it is a user setting if someone not affected by this policy logs in it will still appear on the desktop. 

- to do this follow the chain: User configuration -> Administrative Temp -> Desktop 

- then select the policy remove Bin icon from Desktop

<img width="1189" height="835" alt="image" src="https://github.com/user-attachments/assets/28bddc74-0150-4e79-bf29-f28c84386600" />


- Now be careful with the wording of policies because they can be confusing. The wording of the policy states "Remove Recycling Bin Icon from desktop" which means we want to enable this aas opposed to disabling it. 

<img width="1005" height="916" alt="image" src="https://github.com/user-attachments/assets/e80f72cb-ea58-4be6-b870-563ff8044deb" />

- click ok to confirm

Now go to wks01 and login to Alice, there should be no recycling bin on your desktop now. you can run a gpresult /r command in PowerShell to show the groups and policies that apply to the Alice account. 

<img width="1522" height="1107" alt="image" src="https://github.com/user-attachments/assets/b319dd4b-1f5d-44a8-9fdb-5b039b45941a" />


## Disabling Last logon 

Now were going to set a computer policy which will disable the last logon to be shown when on the sign in page. This will increase security because it means someone attempting to access an account without authorization wont have a definite username to start with. T

this is a computer policy not a user policy so it will take affect as soon as the computers it applies to are started. Instead of a User policy that only takes affect when someone has logged in. 

1. first well return to the AD and create another OU (see above for detailed explanation).

- this time it will be under computers instead of groups 
- same as before youll select create new gpo in this domain and link it here


<img width="371" height="749" alt="image" src="https://github.com/user-attachments/assets/fff33c76-cecc-45b3-9932-7cebe39d7f2b" />

2. now we go to group policy editor
- navigate to security options: Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Local Policies -> Security Options

- scroll down and find Interactive Logon: Dont display username at sign-in

<img width="1165" height="843" alt="image" src="https://github.com/user-attachments/assets/c76497d8-e860-4b34-85bf-e3bd54811def" />

- Right click select properties
- check the box Define this policy with setting and enable 

<img width="610" height="743" alt="image" src="https://github.com/user-attachments/assets/8763e88f-925c-4ef8-9619-2c8bad38221e" />

Again like the previous policy we set it was a negative so to get our end result of a negative( removed) we need to apply it with a policy. Policy is what proves two negatives do make a posive. 

To enable the policies on the wks01 open an elevated command prompt on the workstation and enter the commands: gpupdate /force 

To see that they've been applied enter: gpresult /scope computer /r

<img width="1271" height="1070" alt="image" src="https://github.com/user-attachments/assets/5a6139a6-4d5e-4979-8aff-77d06f7e1dd6" />

if the cirlced section doesnt appear check to make sure that you actually added your computer to the group ive heard that thats a common problem. 

once its applied successfully log out and you should no longer see previous signins

<img width="1524" height="1193" alt="image" src="https://github.com/user-attachments/assets/0a16a725-94a6-40c7-b464-eb3c8b5f4d77" />


## Planning for The Midterm 

### Hostnames and IPs
1. Workstation
- Hostname: wks01-Bran
- IP: 10.0.5.101
2. DHCP
for IP use: hostname -I
for hostname use hostname -f
- Hostname: dhcp01-bran.bran.local
- IP: 10.0.5.3
3. AD
- Hostname: 10.0.5.5
- IP: ad01-bran
4. Firewall
LAN: 10.0.17.109/24
WAN: 10.0.5.2/24
- Hostname: fw1-bran
- IP: 

### Usefull configurations 
1. static  IP config on WKS01 
<img width="269" height="305" alt="image" src="https://github.com/user-attachments/assets/86d18806-e5a0-41b8-9550-6ba2d9099cff" />

2. network config on dhcp
 https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?usp=sharing

3. 



### Useful commands
1. Install putty: curl.exe -L "https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.83-installer.msi" -o C:\Tools\putty-installer.msi
2. 