
## Deployment Guide


**Prerequisites**

To begin, you will need:
  
- Power Apps Studio
- SharePoint
- Office 365
- A copy of the Incentives app zip [package](https://github.com/OfficeDev/<TODO>/blob/master/Package/IncentivesApp/IncentivesApp.zip)

# Step 1: Create new Team for Incentive Power Apps tab

Please ignore this step if you already have a Team. You can continue with *Step 2* to create SharePoint lists.  

1. Open Teams desktop app or open [https://teams.microsoft.com/go#](https://teams.microsoft.com/go#) 
2. Click on the **Teams** tab in the left menu bar
3. Click on **Join or create team** > click **Create team** button
4. Select **Build your team from scratch** > Select **Private** 
5. Provide Team name and description > Click **Next** 
6. After that a popup will open where you need to add members in your created team. Add all the members and then close the popup.
7. The team will get created successfully which will also create a SharePoint site of the same name.

# Step 2: Create SharePoint lists

Incentive apps leverages SharePoint list as a data store. Please follow below steps to create SharePoint list:

It is recommend to execute the PowerShell script to create SharePoint site and list. However you can skip this step and can also manually create the SharePoint list from section `Create SharePoint lists manually`.

* Download and open the PowerShell [Create-Incentive-SharePointList.ps1](https://github.com/OfficeDev/microsoft-teams-apps-incentives/master/blob/Deployment/Create-Incentive-SharePointList.ps1) script in PowerShell Administrator mode by providing its path.
* Script requires 2 parameters i.e. 
   * baseurl: the SharePoint host URL (for e.g. https://m365x699623.sharepoint.com) parameters before running the PowerShell file as below: baseurl
   * sitename: SharePoint site where list will be created. For e.g. Incentives
* Open the PowerShell in adminstrator mode and go to script folder path in PowerShell app. 

* Execute the following script (make sure to replace baseurl and sitename with actual values)

    > .\Create-Incentive-SharePointList.ps1 -baseurl "https://m365x699623.sharepoint.com/" -sitename "Incentives"

   _Note: you will have to provide user credentials for authentication_

* Please navigate to SharePoint site to confirm SharePoints are created. (add screenshot)

    Note: 
	* Please make sure to click on each SharePoint list to see all columns are created, as the same will be linked with Power Apps
	* Images once uploaded are shown under 'Attachments' which is hidden by default. Click on Add column > Show/hide columns >  

* Please copy the name of the site as it will be used in further steps.


 _Tip: The attachments are present by default in every list and you can unhide them by right clicking on it._

### Create SharePoint lists manually 

Please follow below steps only if you are creating SharePoint list manually. 

1. Click on the new option on the left side of page and select List.

  ![createnewlist](/Wiki/Images/createnewlist.png)
 
2. Add list name as **Incentives** (make sure to follow the names of list and columns as provided) and click on create. 
  
3. Add below columns under **Incentives** list:

Note: *While creating each list, no need to add "Title" column, because sharepoint will automatically create that column*

|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|Auto generated unique id by SharePoint|
|Name|Single line of text|Incentive name (upto 30 characters)|
|Points|Number|Incentive points (upto 4 characters)|
|IncentiveCode|Single line of text|Alpha numberic value provided by admin. For e.g. INC1231(upto 10 characters)|
|CreatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|CreatedOn|Date|Incentive created date time stamp|
|DueDate|Date|Incentive expiration date time stamp provided by admin|
|IsIncentiveLive|Boolean|Flag to check if incentive is available |
|UpdatedBy|Single line of text|User object identifier GUID provided by Office 365 connector |
|UpdatedOn|Date|Last updated date time stamp|


4. Repeat the steps to create a new list with name **Rewards**
5. Add below columns under **Rewards** list:

|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|Auto generated unique id by SharePoint|
|Name|Single line of text|Reward name (upto 30 characters)|
|Points|Number|Reward points (upto 4 characters)|
|CreatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|CreatedOn|Date|Reward created date time stamp|
|UpdatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|UpdatedOn|Date|Last updated date time stamp|
  
6. Repeat the steps to create a new list with name **UserIncentives**
7. Add below columns under **UserIncentives** list:

|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|User object identifier GUID provided by Office 365 connector|
|UserName|Single line of text|User name|
|IncentiveName|Single line of text|Incentive name (upto 30 characters)|
|IncentivePoints|Number|Incentive points (upto 4 characters)|
|IncentiveCode|Single line of text|Alpha numberic value provided by admin. For e.g. INC1231 (upto 10 characters)|
|ReceivedOn|Date|Date time stamp|
|ReasonForEdit|Single line of text|Reason for which points are being added or removed|

8. Repeat the steps to create a new list with name **UserRewards**
9. Add below columns under **UserRewards** list:

|Name Of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|User object identifier GUID provided by Office 365 connector|
|UserName|Single line of text|User name|
|RewardName|Single line of text|Reward name (upto 30 characters)|
|RewardPoint|Number|Reward points (upto 4 characters)|
|Status|Single line of text|Whether the reward has been 'claimed' by user or 'claimed' by user|
|VoucherCode|Single line of text|Unique voucher code provided by admins (upto 10 characters)|
|CreatedOn|Date|Date time stamp|


 *The attachments are present by default in every list and you can unhide them by right clicking it* 

# Step 3: Create Incentive admins group 

We highly recommend to create group using below PowerShell script for admins. However you can skip this step to manually create group from Azure subscription.

1. Open the file GroupIdPowerShellScript.ps1 file in PowerShell Administrator mode by providing its path (Admin can download the PowerShell file inside 'Script' of the repository).
2. Admin has to provide 'groupname' parameters before running the PowerShell file 
3 Execute the following script

   > .\GroupIdPowerShellScript.ps1 -groupName "incentive_admins"

4. You can get the groupID after running the script i.e. groupname_groupID
5. Copy the groupID as it will be needed in further steps


Please follow below steps if you have Azure subscription 

1. Navigate to https://aad.portal.azure.com/#blade/Microsoft_AAD_IAM/GroupsManagementMenuBlade/AllGroups
2. Click on + New group > fill the details > Create 

   ![addgroup](/Wiki/Images/AddGroup.png)

3. After successfully creating the group,click on that particular group where you can get the Group ID. 

   ![groupID](/Wiki/Images/GetGroupID.png)

4. For adding members in that group, click on members > + Add members

   ![Adding_members](/Wiki/Images/Adding_members.png)

   ![Adding_members2](/Wiki/Images/Adding_members2.png)

5. Add yourself also as a member of that group.   

6. Copy the groupID as it will be needed in further steps


# Step 4: Giving Permission to SharePoint List

1. Go to SharePoint site > click Settings icon in the side header > click **Site permissions** > **Advanced Permissions settings** 
2. Click on 'Grant Permission' on top left corner.
3. Add the group name meant for admin users in the popup and and click on Share.

	![permission](/Wiki/Images/permission.png)

# Step 5: Import Package in Power Apps using zip file

1. Navigate to Power Apps. [Click here](https://make.powerapps.com)
2. Click on Apps in the left side pane and click on Import canvas app.
3. Import the [package](https://github.com/OfficeDev/<todo>) zip file.
4. Click on the wrench icon present under ‘Action’ label to changes the name of the app. Change the name of the app and click on save.

	![ImportPackage1](/Wiki/Images/ImportPackage1.png)

5. Click on import button at bottom. 
6. You will see a successful image as below:

	![ImportPackage2](/Wiki/Images/ImportPackage2.png)
	![ImportPackage3](/Wiki/Images/ImportPackage3.png)


#Step 6: Edit Data source

1. Click on **Open app** link when zip package is successfully imported. You will be redirected to Power Apps portal.
  
2. Click on **Open** menu at the left side > **Power Apps** > Incentives App which you have imported.
3. The app will request your permission to use all the listed data connections.

	![AllowConsentPopUp](/Wiki/Images/13_AllowConsentPopUp.png)
  
4. Once the app opens, in the horizontal menu, click on **View** and select **Data sources**.
5. Search for SharePoint and select it.

	 ![selectsharepoint](/Wiki/Images/6_selectsharepoint.png)
 
6. Enter the newly created SharePoint URL in pop-up window.

	![SharePointDatasource_1](/Wiki/Images/SharepointDatasource_1.png)

7. Choose Incentives, Rewards, UserIncentives, UserRewards lists and select connect.

	![chooseList](/Wiki/Images/chooseList.png)

8. On app 'OnStart' function, paste the groupId of the admin group which you have created before.

  ![AdminGroup9](/Wiki/Images/AdminGroup9.png)

# Step 7: Share Power Apps

1. Admin needs to share the app to all individuals who will be using the app.

2. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

3. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

	![SharingApp1](/Wiki/Images/SharingApp1.png)

4. Click on 3 dots (Options) for your app and click on Share.

5. Enter the group name meant for users in the popup and click on Share. You can also add additional members if needed. This is required to allow members to access Incentives app. 


# Step 8: Export Teams Package

1. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

2. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

3. Click on 3 dots (Options) for your app and click on Add to Teams.

	![SharingApp1](/Wiki/Images/SharingApp1.png)

4. Click on Download App in the popup to download a zip package.

# Step 9: Adding app to teams

1. Go to Teams > Apps (in the left menu) > Upload a Custom App.
2. Select the downloaded zip package from the previous step.
3. Click on Add > Add to a team in the popup.
4. Select the team created in Step 1.
5. Click on **Setup a tab**.

	![AddToTeams1](/Wiki/Images/AddToTeams1.png)
 
6. The description for the app will be shown in the popup, click on Save. 
7. You will be able to see the app in the tab.

![AddToTeams2](/Wiki/Images/AddToTeams2.png)
