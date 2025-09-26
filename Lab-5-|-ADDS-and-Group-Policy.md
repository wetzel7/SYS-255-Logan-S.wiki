## Lab Synopsis: 


The objectives for this lab are as follows; Creating an organizational unit in the domain, creating a group policy that enforces various options, and applying settings to the groups and computers in the newly created OU -Lab Source

***

### Lab Procedure:

#### OU Structure Creation

1. Open AD Users and Computers, going to create an organization unit called "SYS255", adding child OU's in the OU created for Accounts, Computers, and Groups

> <img width="615" height="325" alt="{E201A0E7-E986-4DE1-B53E-65457C5A0972}" src="https://github.com/user-attachments/assets/e2660383-52e2-46dc-a065-2a57ad1369ce" />

> <img width="152" height="84" alt="{C647E5BA-D464-4B52-8409-A10500F72A9D}" src="https://github.com/user-attachments/assets/eab45aef-4832-4fc9-bb66-885daef1106b" />

2. Creating users and groups, Within the accounts OU, create the users Alice, Bob, and Charlie
> When creating accounts for other users, it is wise to allow them to create a new password at first login.  For purposes of the lab, you can clear this check mark. (User must change password at next logon)
>
> <img width="659" height="406" alt="{8F687CC1-57FF-4068-BE10-D406C3FEE562}" src="https://github.com/user-attachments/assets/c3710b3b-5715-461a-a099-548c49cd7203" />

3. Drag WKS01 from the existing logan.local\computers folder to the SYS255 Computers folder, accepting the popup when doing so 

<img width="530" height="254" alt="{F53723D3-195F-4746-BFBC-9223999BC966}" src="https://github.com/user-attachments/assets/c3762164-86fc-4798-8e95-47dc2c41c359" />

4. Within the SYS255\Groups OU, add a global security group called custom-desktop with users Alice and Bob (not Charlie) as members, using right click and properties to add members

<img width="429" height="362" alt="{BBC9CAAC-4A07-4C3E-9BDB-B9DC7BEAC1FF}" src="https://github.com/user-attachments/assets/8313645d-495f-4a2b-ad77-4461102b1f28" />

<img width="522" height="462" alt="{8D670CDE-B79C-40D8-B4CE-060839DF54D3}" src="https://github.com/user-attachments/assets/f95474a1-315c-4a33-bcf7-bee7cc633f35" />

> Groups best practice: Many times, organizations will have a number of groups defined in their AD domain. For this reason, it is a best practice to have a naming convention that purposefully describes what the groups do. A lot of times, groups allow or disallow users permission to folders and resources on the network. For this reason, a commonly found group membership is in the form of something like this:
DepartmentName_RW_ACL or GP_WindowsIESettings_ACL. 
This gives administrators an idea of what the group is for, and who may need to be a member.

#### Group Policy - Users

1. Navigate through the server manager dashboard through tools to the group policy management window, selecting the SYS255 OU and creating a new group policy object (GPO) called sys255-desktop

<img width="126" height="92" alt="{249B2BE5-A809-4844-997F-C5CAEDC03BD8}" src="https://github.com/user-attachments/assets/29d49938-d2f2-4771-a3fb-be8ec570e8a3" />

2. This group policy should only apply to the users in the OU who are members of the custom-desktop security group created earlier, navigate to the scope tab of the sys255-desktop and add custom-desktop to the security filtering, and removing authenticated users from the filter

3. Add domain computers to the filter

4. Select the delegation tab, selecting domain computers, and removing the apply group policy, changing it to deny as shown below. Once done setting/defining who this policy applies to, we are ready to author what the policy does

<img width="352" height="445" alt="{FB9DC56E-B272-48C9-9932-2F3216ACA8A8}" src="https://github.com/user-attachments/assets/aa5fcadb-8f2e-4447-b061-f643822b40a1" />

<img width="409" height="189" alt="{3B99287A-B827-4FE5-8786-5D20857899ED}" src="https://github.com/user-attachments/assets/d845a727-5eee-4b30-bab1-7fd78a8acdad" />

5. Navigate to edit the sys255-desktop policy

<img width="351" height="512" alt="{5FCBE65F-4AF1-48D6-8839-294B3F70D618}" src="https://github.com/user-attachments/assets/817643a4-6fbc-47e9-a7ed-9e6a002b0443" />

> This is the bulk of the group policy editor on a Windows server where we can define computer and user settings. Remember: COMPUTER settings are applied when workstations turn on, where USER settings apply after users login. 
>
>There are a handful of settings here that we can define and really control the experience of the workstation in this domain. This is commonly used to control things such as, but not limited to: desktop backgrounds, browser settings, password policies, network shares, printers, redirected folders, Microsoft Bitlocker, application allowed list policies, logon scripts, etc.

6. Users are revolting against the recycle bin, we are going to nuke it. Find the remove recycle bin icon setting under user configuration and click edit policy in the group policy editor, enable it

Deliverable: Login to WKS01 as Alice, and your desktop should not include the Recycle Bin.  Provide a screenshot showing both your VM name, the lack of Recycle Bin, and the results of gpresult /r (using Alice's account).

<img width="558" height="676" alt="{B5120F81-04F9-40AB-B214-7BA9E5D4653C}" src="https://github.com/user-attachments/assets/a413f9a5-fa6d-460f-ac0b-e6225ef67489" />

#### Group Policy - Computers

1. Disable the last login display, navigate to group policy management once again and create a new GPO in SYS255\computers called DisableLastLogin

2. Make sure that the security filter on this policy applies to domain computers, not authenticated users, so similar to earlier edit the policy so that domain computers is applied in the security filtering and not authenticated users. 

3. Navigate the DisableLastLogin policy to enable the Don't display last signed-in option

<img width="747" height="413" alt="{D20A5471-0482-4416-A598-99CEF0776A07}" src="https://github.com/user-attachments/assets/290cc414-bbf3-4bcc-8aec-a6aa6d6ac2f0" />

Complete remaining deliverables
