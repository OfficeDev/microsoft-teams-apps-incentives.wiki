## Data Stores

Incentives app uses Office 365 connectors to get user information and uses SharePoint list to store these information along with their incentive and reward records. 
Following are data stores:

### SharePoint List

Incentives app keeps the track of activities, rewards, activities completed, points gained, reawards grabed by user etc. using following 4 SharePoint lists:

**Incentives**

Incentives list stores the details of all incentives created by admins. 

|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|Auto generated unique id by SharePoint|
|Name|Single line of text|Incentive name (up to 30 characters)|
|Points|Number|Incentive points (up to 4 characters)|
|IncentiveCode|Single line of text|Alpha numberic value provided by admin. For e.g. INC1231 (upto 10 characters)|
|CreatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|CreatedOn|Date|Incentive created date time stamp|
|DueDate|Date|Incentive expiration date time stamp provided by admin|
|IsIncentiveLive|Boolean|Flag to check if incentive is available |
|UpdatedBy|Single line of text|User object identifier GUID provided by Office 365 connector |
|UpdatedOn|Date|Last updated date time stamp|


**Rewards**

Rewards list stores the details of all rewards created by admins.   


|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|Auto generated unique id by SharePoint|
|Name|Single line of text|Reward name (upto 30characters)|
|Points|Number|Reward points (upto 4 characters)|
|CreatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|CreatedOn|Date|Reward created date time stamp|
|UpdatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|UpdatedOn|Date|Last updated date time stamp|



**UserIncentives**

UserIncentives list stores the details of incentives received by users. 


|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|User object identifier GUID provided by Office 365 connector|
|UserName|Single line of text|User name|
|IncentiveName|Single line of text|Incentive name (upto 30 characters)|
|IncentivePoints|Number|Incentive points (upto 4 characters)|
|IncentiveCode|Single line of text|Alpha numberic value provided by admin. For e.g. INC1231 (upto 10 characters)|
|ReceivedOn|Date|Date time stamp|
|ReasonForEdit|Single line of text|Reason for which points are being added or removed|

**UserRewards**

UserRewards list stores the details of rewards received by users.  

|Name Of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|User object identifier GUID provided by Office 365 connector|
|UserName|Single line of text|User name|
|RewardName|Single line of text|Reward name (upto 30 characters)|
|RewardPoint|Number|Reward points (upto 4 characters)|
|Status|Single line of text|Whether the reward has been 'claimed' by user or 'claimed' by user|
|VoucherCode|Single line of text|Unique voucher code provided by admins (upto 10characters)|
|CreatedOn|Date|Date time stamp|

Note: *In SharePoint, "Title" column will get automatically created for each list*
The attachments are present by default in every list and you can unhide them by right clicking it 
 
### Office 365 Users

Office 365 Users is the Office 365 connector which provides signed in user's following information: 

- Email id: Email id of signed in user
- Name: Display name of user 

### Office 365 Groups

Office 365 Groups is the Office 365 connector which provides Office 365 group information for signed in user: 

- Group members: List of all members in Office 365 group (Team). 
- Owner: List of owners in Office 365 group (Team). 

