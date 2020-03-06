## Data Stores

Incentives app uses Office 365 connectors to get user information and uses SharePoint lists for data storage.



### SharePoint List

Incentives app keeps the track of list of activities and rewards, activities completed, no. of points accumulated, rewards collected etc. for each user using SharePoint lists as outlined below:

**Incentives**

Incentives list stores the details of all activities created by Admins. 

|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|Auto generated unique id by SharePoint|
|Name|Single line of text|Activity name (up to 30 characters)|
|Points|Number|Activity points (up to 4 digits)|
|IncentiveCode|Single line of text|Alpha numberic value provided by admin. For e.g. INC1231 (upto 10 characters)|
|CreatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|CreatedOn|Date|The date when an activity is created|
|DueDate|Date|The date when the activity is supposed to become inactive|
|IsIncentiveLive|Boolean|Flag to check if activity is available |
|UpdatedBy|Single line of text|User object identifier GUID provided by Office 365 connector |
|UpdatedOn|Date|The date when the record was last updated|


**Rewards**

Rewards list stores the details of all rewards created by Admins.   


|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|Auto generated unique id by SharePoint|
|Name|Single line of text|Reward name (upto 30 characters)|
|Points|Number|Reward points (upto 4 digits)|
|CreatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|CreatedOn|Date|The date when the reward was created|
|UpdatedBy|Single line of text|User object identifier GUID provided by Office 365 connector|
|UpdatedOn|Date|The date when the record was last updated|



**UserIncentives**

UserIncentives list stores the details of activities completed by users. 


|Name of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|User object identifier GUID provided by Office 365 connector|
|UserName|Single line of text|User name|
|IncentiveName|Single line of text|Activity name (upto 30 characters)|
|IncentivePoints|Number|Activity points (upto 4 characters)|
|IncentiveCode|Single line of text|Alpha numberic value provided by admin. For e.g. INC1231 (upto 10 characters)|
|ReceivedOn|Date|The date on which the activity is completed|
|ReasonForEdit|Single line of text|Reason for which points are being added or removed|

**UserRewards**

UserRewards list stores the details of rewards received by users.  

|Name Of Column|Type|Comment|
|---|---|---|
|Title|Single line of text|User object identifier GUID provided by Office 365 connector|
|UserName|Single line of text|User name|
|RewardName|Single line of text|Reward name (upto 30 characters)|
|RewardPoint|Number|Reward points (upto 4 digits)|
|Status|Single line of text|Status of the reward i.e. whether it is Requested or Approved|
|VoucherCode|Single line of text|Unique voucher code assigned to the reward by Admins (upto 10 characters)|
|CreatedOn|Date|The date on which the reward was approved by Admins|

 
### Office 365 Users

Office 365 Users is the Office365 connector which provides signed in user's information: 

- Email id: Email id of signed in user
- Name: Display name

### Office 365 Groups

Office 365 Groups is the Office 365 connector which provides Office 365 group information for signed in user: 

- Group members: List of all members in Office 365 group (Team). 
- Owner: List of owners in Office 365 group (Team). 