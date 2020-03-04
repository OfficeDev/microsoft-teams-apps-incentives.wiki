## Incentives App Template

Incentives is a Teams Power App template designed to incentivize and track participation in training and other roll out activities like Town Hall Attendance.
The app is based on a system of rewarding success and effort in the workplace by allowing employees to earn prizes or recognition once they complete nominated activities.

Details:
- Employees participate in incentivized events or activities and then enter a unique code in the App, thus receiving points for each activity. The unique code is set when an activity is created by Admins and passed onto the participants on completion of the activity.
- Employees can track their progress on the Leaderboard
- Points can be redeemed for Rewards (Coffee, Food, Shopping, etc…)
- The organization can then leverage the data to track and report on progress associated with employee participation

The usual app workflow would be
- App Admins will create activities and assign points for each activity. They will also create rewards and set the min no of points that users will have to accumulate to be eligible for those rewards.
- End users on completion of an activity will be awarded the set no of points for the activity. They will start accumulating points for each activity they complete.
- They will be able to request rewards once they become eligible for them and choose to claim one or more of them
- For every reward requested by end users, Admins will approve the request by providing a unique voucher code for the reward which can be then redeemed by end users at retail outlets/cafeteria etc.

The app is divided into two modules:

**Home**

This is the app landing page that is displayed to the users once they login to the app. The page is divided into 5 sections
1. **Collect your points**: Users will be able to collect points by entering unique codes for each activity.
2. **Leaderboard**: Shows the user's current ranking compared to peers within the organization. 
3. **Rewards**: Shows a catalog of rewards which are available.
4. **Your progress**: Shows metrics related to user's current progress like Accumulated points, No of rewards collected etc.  
5. **Activities with incentives**: Shows the list of activities which are currently running and active.

![UserPage](/Wiki/Images/HomePage.png)
**Admin**

Before the apps can be used by users, admin will have to log in to the app and create incentives. Admin will log in to the app in the usual way and will be redirected to the landing/home page. Admins will be able to see a link to navigate to the admin page from the home page. 
The admin page will have the following tabs:
1. Approve rewards
 - Adjust points
 - Update activities
 - Update rewards

Admin users can navigate back to the home page at any point of time. They will be able to perform all the activities that an end user can perform.




- [Solution overview](Solution-Overview)

     - [Data stores](Data-stores)

- Deploying the app

     - [Deployment guide](Deployment-guide)
     - [Troubleshooting](Troubleshooting)
