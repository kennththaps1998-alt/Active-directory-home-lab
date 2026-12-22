# Active Directory Home Lab (VMware)
A hands-on virtual lab environment built using VMware to practice core Windows Server administration, Active Directory Domain Services (AD DS), and identity management concepts.

## 🎯 Lab Objectives
* Install Active Directory (AD) In Server Manager.
  <img width="933" height="416" alt="loading active directory" src="https://github.com/user-attachments/assets/63342877-7b63-475f-b8b0-eecd5c1cdf11" />
<img width="959" height="421" alt="install AD" src="https://github.com/user-attachments/assets/964b373e-74ad-4f05-82a9-072665357449" />

* Install DNS services and Configure primary DNS Suffix of ther computer
  <img width="956" height="421" alt="installing DNS Server" src="https://github.com/user-attachments/assets/921bada2-f3dd-4231-b6fb-9233c5179d50" />
<img width="3822" height="1780" alt="configuring primary dns" src="https://github.com/user-attachments/assets/768ec7f0-3704-40af-8c4e-746861eea961" />

* I configured the "Forward Lookup Zone that maps domain names to IP Address
  <img width="3839" height="1794" alt="zone file for DNS" src="https://github.com/user-attachments/assets/a837d59d-5738-449e-af88-1fa95e8f01d9" />
<img width="3827" height="1797" alt="DNS forward zone configured" src="https://github.com/user-attachments/assets/a70ac7ff-5386-4e0b-bdda-12bb60555d26" />

* Install or promote Server to the Domain Controller
  <img width="3797" height="1784" alt="installation of Domain Controller" src="https://github.com/user-attachments/assets/e8255ada-8c07-4693-8978-746d23ea8f9d" />

*Server now is joined to a "Domain" no more "Workgroup"
<img width="3840" height="1784" alt="changed Workgroup to Domain" src="https://github.com/user-attachments/assets/2ce17d48-a503-4d55-8f62-936baa7357a4" />

## I will be joining two Windows 11 Pro client Machines to the Domain
<img width="3837" height="1852" alt="image" src="https://github.com/user-attachments/assets/5315cfa2-e92f-4065-baee-70630485c4e8" />
<img width="3831" height="1854" alt="image" src="https://github.com/user-attachments/assets/9d9d9107-89a0-4659-a449-21879f9d3429" />

## I will Troubleshoot the problem that resist Clients to Join the Domain 
*I identified h the problem from PC1 & PC2 is that the DNS IP is the same as the gateway IP that prevents the Clients to join the Domain
<img width="2391" height="1614" alt="image" src="https://github.com/user-attachments/assets/d77d0865-f5a7-42f8-91e4-9bd1f77d4000" />
<img width="2725" height="1293" alt="image" src="https://github.com/user-attachments/assets/744f9e13-f5da-4de7-a8ba-fca60806020d" />

## first i will change the DNS of Windows Client Machines to point to the Servers IP Address (192.168.196.128) so that it can join the Domain.
<img width="3826" height="1770" alt="image" src="https://github.com/user-attachments/assets/8343bdaf-8ed1-41f5-b7db-7e50c8f3ee9f" />
<img width="2722" height="1609" alt="image" src="https://github.com/user-attachments/assets/42d073ef-b783-4dba-954b-2970f6a5c9e0" />

## I Confirmed that the DNS is pointing to the Domain and i will now join the Clients to Domain
*Confirmation of Windows DNS to Server IP 192.168.196.128
<img width="2720" height="1680" alt="image" src="https://github.com/user-attachments/assets/f34355c1-a56a-4940-ac0b-a14e4be6fe94" />

*The Machine now can ask the Domain Controller to join Active Directory and it wants the Administrator's Authentication 
<img width="2374" height="1602" alt="image" src="https://github.com/user-attachments/assets/90049a80-94f8-4780-9b82-6ec90f787e4d" />
<img width="2374" height="1495" alt="image" src="https://github.com/user-attachments/assets/33a534b5-9a03-44f4-a8ef-6094fc694515" />

## Checking that Both clients appear on Active Directory Users and Computers
<img width="3740" height="1670" alt="image" src="https://github.com/user-attachments/assets/e5b0554a-bdb5-488c-b510-d75dcca5909d" />

## 1 How to Create and organize Organizational Units (OUs), Users, Management of Reset Disable and Expiration of change passwords
* The goal of this lab is to understand how organizational Units are created while prioritizing the management of passowords.
* If I were to explain what is (OUs) in simple terms, "OUs" are Active Directory containers that help you to "Organize Users and Computers by department, role or location".
They help us "Apply policies selectively"-for example, restrict software installation for Department like Sales while allowing Department of IT to manage Applications. It simplifies the "Administration of accounts and devices together" unlike devices that are in a Workgroup

## 1.1 Creating our first Organizational Unit
* while inside the Server Manager , Go to "Tools" and select "Active Directory Users & Computers". Click on "homelab.local" but maybe yours will be named differently. The selection of the "homelab.lab" should have a blue boarder shaded to show that it is selected  
<img width="3832" height="1781" alt="image" src="https://github.com/user-attachments/assets/ec8d3515-15a3-4071-9c3d-dcc2beb53240" />

* Right click on "homelab.local" and select "New" and go to the option of "Organisational Unit"
<img width="3820" height="1815" alt="image" src="https://github.com/user-attachments/assets/239e19c3-e385-4e05-8f70-90ad42f6eb32" />

* Once Selected it will ask you the name of OU, I prefer to name it SALES. (CAUTION :- ALWAYS LEAVE THE "PROTECT CONTAINER FROM ACCIDENTAL DELETION TICK ✔ ON). 😂Think about it as an intern in the company and I delete the SALES Container what will happen "Users will lose Access, Computers lose Domain Trust" We do not want that 🤦‍♂️
<img width="3806" height="1797" alt="image" src="https://github.com/user-attachments/assets/2d27a0ce-d022-40fa-b272-2d19850da691" />

* Now that the SALES container appears under the "homelab.local".
<img width="3837" height="1795" alt="image" src="https://github.com/user-attachments/assets/3a0487c7-d0e4-4822-b3be-48dd21ab9db8" />

*Sometimes lets say your IT Manager tasks you to delete OU container, to delete an OU container. You go to "View" and select "Advanced features". 
*Pay attention to the display of normal appearance of how things appear compare to how when you have selected the "View and Advanced features"
*The Advanced features allows you to delete the OU, once done, unclick the Advanced features
<img width="3837" height="1795" alt="image" src="https://github.com/user-attachments/assets/204492b9-5542-480c-b75b-d2231b045f67" />
<img width="3803" height="1792" alt="image" src="https://github.com/user-attachments/assets/c1764c1b-4f9d-49e8-88ba-b106339960bc" />

*For learning 📖 purposes I have created four OUs "SALES, QUALITY ASSURANCE , HUMAN RESOURCE and INFORMATION TECH
<img width="3816" height="1814" alt="image" src="https://github.com/user-attachments/assets/eb9f3aad-2f54-44e1-9f39-d96f771c3925" />

## 1.2 We will be Creating and Managing Users in Active Directory
* So previously I learned how to create "Organizational Unit", now I will be adding/joining users into OUs in our Active Directory. 
* To add a user to OU, first go to "Tools" and Select "Active Directory Users & Computers", Select the OU you going to join the User too, right click and go to "New" and Select "User".
<img width="1678" height="1044" alt="image" src="https://github.com/user-attachments/assets/49fc9135-b708-49c4-a368-0d0824fafc9b" />

* Pop up Screen with "New Object-User will appear then you enter the credentials of the new User, according to the organization's policy for that Department or OU. After entering the credentials you click "Next Button"
<img width="1675" height="1043" alt="image" src="https://github.com/user-attachments/assets/eec69c7c-45b8-4f73-bb19-fef95b327556" />

## Because of this is a "homelab" I will be creating alot of Users, for simplicity of passwords, I will be creating short passwords, Users will not change their passwords on their next logon stage. But I will show how to change/troubleshoot the error message regarding the "Windows cannot set the password for HR1 because the password does not meet the password policy requirement, minimum password length & Complexity.
*Once entered password for the user, click next, followed by finish and the error message will appear.
<img width="1674" height="1044" alt="image" src="https://github.com/user-attachments/assets/39aada79-bbe6-41ec-9f8e-9a6201da6e00" />
<img width="795" height="564" alt="image" src="https://github.com/user-attachments/assets/8a37b5db-6ca8-480e-952d-aa9911d3e8e1" />
<img width="1671" height="1015" alt="image" src="https://github.com/user-attachments/assets/827a230e-9b95-4f71-ac18-93b40233755f" />

## ⚠⚠ NOTE:- Remember in the real job, changing the default settings of "Password Policy" can create a cybersecurity vulnerability for Hackers to brute force the weak passwords of the user machines, keep in mind that this can map to "Mitre Att&ck T1110.003 – Password Spraying & 1110.001 – Password Guessing" ⚠⚠

 * 👆 To troubleshoot the error message, go to "Tools on Server Manager" and go to "Group Policy Management" click the Domain and expand it, click the "Default Domain Policy and click eidt.
<img width="1672" height="1043" alt="image" src="https://github.com/user-attachments/assets/498bbc0b-f866-4287-a700-b1f23be6c40b" />

* Clicks on Policies and go to "Windows Settings" and expand it. 
<img width="908" height="661" alt="image" src="https://github.com/user-attachments/assets/5ecea858-1727-4aa5-b5f3-7fefcaabe7f4" />

* followed by clicking the "Security Settings"
<img width="1832" height="919" alt="image" src="https://github.com/user-attachments/assets/116ebed8-7c5a-4072-aa86-6f9ec209238f" />

* Go to "Account Policies" and click "Password Policy"
<img width="791" height="588" alt="image" src="https://github.com/user-attachments/assets/703c50e3-ab4a-4f0b-9090-49be5e0dd666" />

** Note :- because this is a "homelab" I will set the following "Enforce password history" , "Minimum password age", "Minimum password length" to 0 && disable "Password must meet complexity requirements", but in real working life this should be enforced in an organization.
<img width="294" height="250" alt="image" src="https://github.com/user-attachments/assets/f08e3969-ba7c-450d-b8ad-b5cff4c9e295" />
<img width="297" height="238" alt="image" src="https://github.com/user-attachments/assets/c827a9f4-25c5-4865-98bc-65403b2abb70" />
<img width="397" height="288" alt="image" src="https://github.com/user-attachments/assets/c8a0ce36-4e62-419a-98e1-7da088606302" />
<img width="354" height="253" alt="image" src="https://github.com/user-attachments/assets/5b507ae4-b9e8-4c35-b95a-8d7da36d18c6" />

* To update the configurations we just did, we go to "Terminal(Admin)" and type this command "gpupdate"
<img width="1169" height="654" alt="image" src="https://github.com/user-attachments/assets/d9a3c8fb-6263-48f8-a587-a703a15be7aa" />

* Now we going to create users for each OU, HR, SALES & IT 
<img width="453" height="375" alt="image" src="https://github.com/user-attachments/assets/6d0d8683-de57-4f9f-b2ba-3e637b8fc5ce" />
<img width="435" height="369" alt="image" src="https://github.com/user-attachments/assets/b63efae5-8c89-4a62-8e09-18c813e48d50" />
<img width="432" height="379" alt="image" src="https://github.com/user-attachments/assets/897bf268-0843-43a4-ac69-fb631775a6fb" />
<img width="748" height="515" alt="image" src="https://github.com/user-attachments/assets/58b3ea0d-3145-48e0-905d-26f52911d75e" />
<img width="745" height="516" alt="image" src="https://github.com/user-attachments/assets/e3e7f0e9-adc5-471e-92e9-659dbb9e03e8" />
<img width="742" height="519" alt="image" src="https://github.com/user-attachments/assets/94b167a2-ed04-498e-8420-ff39eee07ce2" />




