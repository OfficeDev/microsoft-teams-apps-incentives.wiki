**Prerequisites**

To begin, you will need:
  
- Power Apps Studio
- SharePoint
- [Office 365 Groups connector](https://docs.microsoft.com/en-us/connectors/office365groups/)
- A copy of the Incentives app zip [package](https://github.com/OfficeDev/microsoft-teams-apps-incentives/blob/master/Deployment/IncentivesApp.zip?raw=true)

# Step 1: Create SharePoint lists

Please follow below steps to create a new SharePoint site and lists:

We recommend to use below PowerShell script to create SharePoint site and list. However if you do not have permission(or not able to do so due to other security parameters in tenant) then please skip PowerShell exceution and refer manual SharePoint site creation under [Create SharePoint lists manually](https://github.com/OfficeDev/microsoft-teams-apps-incentives/wiki/Deployment-guide#create-sharepoint-lists-manually).

* Download and open the PowerShell [Create-Incentive-SharePointList.ps1](https://github.com/OfficeDev/microsoft-teams-apps-incentives/blob/master/Deployment/Create-Incentive-SharePointList.ps1) script in PowerShell Administrator mode by providing its path.
* Script requires 2 parameters i.e. 
   * baseurl: the SharePoint host URL (for e.g. https://m365x699623.sharepoint.com) parameters before running the PowerShell file as below: baseurl
   * sitename: SharePoint site where list will be created. For e.g. Incentives
* Open the PowerShell in adminstrator mode and go to script folder path in PowerShell app. 

* Execute the following script (make sure to replace baseurl and sitename with actual values)

    > .\Create-Incentive-SharePointList.ps1 -baseurl "https://m365x699623.sharepoint.com/" -sitename "Incentives"

   _Note: you will have to provide user credentials for authentication_

* Click on Site Content on left menu bar and confirm if there are 4 SharePoint lists created successfully. 

    Note: 
	* Please make sure to click on each SharePoint list to see all columns are created, as the same will be linked with Power Apps
	* Images once uploaded are shown under 'Attachments' which is hidden by default. Click on Add column > Show/hide columns >  

* Please copy the name of the site as it will be used in further steps.


 _Tip: The attachments are present by default in every list and you can unhide them by right clicking on it._

### Create SharePoint lists manually 

Please follow below steps only if you are creating SharePoint list manually. 

1. Click on the new option on the left side of page and select List.

  [[/Images/createnewlist.png|Create new SharePoint list]]
 
2. Add list name as **Incentives** (make sure to follow the names of list and columns as provided) and click on create. 
  
3. Add below columns under **Incentives** list:

Note: *While creating each list, no need to add "Title" column, because SharePoint will automatically create that column*

|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|Auto generated unique id by SharePoint|
|Name|Single line of text|Incentive name (upto 30 characters)|
|Points|Number|Incentive points (upto 4 characters)|
|IncentiveCode|Single line of text|Alpha numeric value provided by admin. For e.g. INC1231(upto 10 characters)|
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
|Name|Single line of text|Reward name (up to 30 characters)|
|Points|Number|Reward points (up to 4 characters)|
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
|IncentivePoints|Number|Incentive points (up to 4 characters)|
|IncentiveCode|Single line of text|Alpha numeric value provided by admin. For e.g. INC1231 (up to 10 characters)|
|ReceivedOn|Date|Date time stamp|
|ReasonForEdit|Single line of text|Reason for which points are being added or removed|

8. Repeat the steps to create a new list with name **UserRewards**
9. Add below columns under **UserRewards** list:

|Name Of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|User object identifier GUID provided by Office 365 connector|
|UserName|Single line of text|User name|
|RewardName|Single line of text|Reward name (up to 30 characters)|
|RewardPoint|Number|Reward points (up to 4 characters)|
|Status|Single line of text|Set status as 'Claimed' or 'Approved'|
|VoucherCode|Single line of text|Unique voucher code provided by admins (up to 10 characters)|
|CreatedOn|Date|Date time stamp|


 *The attachments are present by default in every list and you can unhide them by right clicking it* 

# Step 2: Create Incentive admins group 

Please ignore this step from 1-7 if you already have a team of admins(who have privilege to manage and share incentive & rewards) and continue with #8. 

1. Open Teams desktop app or open [https://teams.microsoft.com/go#](https://teams.microsoft.com/go#) 
2. Click on the **Teams** tab in the left menu bar
3. Click on **Join or create team** > click **Create team** button
4. Select **Build your team from scratch** > Select **Private** 
5. Provide Team name and description > Click **Next** 
6. After that a popup will open where you need to add members in your created team. Add all the members and then close the popup.
7. Confirm if new team is created successfully. 
8. Next to team name, click on the "..." and select "Get link to team".

   [[/Images/ID1.png|Get link]]

9. Click on "Copy" to copy the link to clipboard and get the groupId query string value as shown below:

   [[/Images/ID2.png|Get group id]]
 
10. Copy the groupId as it will be used in further steps (Step 4 > #8)

   [[/Images/ID3.png|Copy group id]]


# Step 3: Import Package in Power Apps using zip file

1. Navigate to Power Apps. [Click here](https://make.powerapps.com)
2. Click on Apps in the left side pane and click on Import canvas app.
3. Import the [package](https://github.com/OfficeDev/microsoft-teams-apps-incentives/blob/master/Deployment/IncentivesApp.zip?raw=true) zip file.
4. Click on the wrench icon present under ‘Action’ label to changes the name of the app. Change the name of the app and click on save.

	[[/Images/ImportPackage1.png|Import package step 1]]

5. Click on import button at bottom. 
6. You will see a successful image as below:

	[[/Images/ImportPackage2.png| Import package step 2]]
	
# Step 4: Edit Data source

1. Click on **Open app** link when zip package is successfully imported. You will be redirected to Power Apps portal.
  
2. Click on **Open** menu at the left side > **Power Apps** > Incentives App which you have imported.
3. The app will request your permission to use all the listed data connections. 
4. Go to left menu > click **View** and select **Data sources**.
5. Search and select SharePoint 

	 [[/Images/6_selectsharepoint.png|Select SharePoint]]
 
6. Enter the created SharePoint URL created in Step 1 in pop-up window.

	[[/Images/SharepointDatasource_1.png|Select data source]]

7. Select Incentives, Rewards, UserIncentives, UserRewards lists check boxes and click connect.

	[[/Images/chooseList.png|Select SharePoint list]]

8. On left menu > select Tree view > app > under formula bar at the top > 'OnStart' function. Replace the `Enter your GroupId here` with the Admin team group id created in Step 3.

      [[/Images/AdminGroup9.png|Admin group id]]

# Step 5: Share Power Apps

1. Admin needs to share the app to all individuals who will be using the app.

2. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

3. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

	[[/Images/SharingApp1.png|Share App]]

4. Click on 3 dots (Options) for your app and click on Share.

5. Enter the group name meant for users in the popup and click on Share. You can also add additional members if needed. This is required to allow members to access Incentives app. 


# Step 6: Export Teams Package

1. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

2. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

3. Click on 3 dots (Options) for your app and click on Add to Teams.

	[[/Images/SharingApp1.png|Share apps]]

4. Click on Download App in the popup to download a zip package.

# Step 7: Adding app to Teams

1. Go to Teams > Apps (in the left menu) > Upload a Custom App.
2. Select the downloaded zip package from the previous step.
3. Click on Add > Add to a team in the popup.
4. Select the team created in Step 1.
5. Click on **Setup a tab**.

	[[/Images/AddToTeams1.png|Add to Teams]]
 
6. The description for the app will be shown in the popup, click on Save. 
7. You will be able to see the app in the tab.

   [[/Images/AddToTeams2.png|Add as tab]]