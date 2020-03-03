# Solution overview

Incentives app is created using Power Apps platform which leverages services such as Power Apps and connectors such as SharePoint List, Office 365 Users, Office 365 Groups.

**Power App**

The app package contains the manifest JSON file, Power App configuration files which also include the .msapp file. 
* During first time sign-in, user will be asked to provide consent to access SharePoint site as configured in app, Office 365 Users & Office 365 groups. 
* Once sign-in, Office 365 group connector will fetch the list of all team members within a tenant.
  
The Incentives Power App is having two pages i.e Home page and Admin page.

When the user logs in the app, after authentication the user will land on the home page.

Here the user can perform the following functions: 
- Can view and request incentives
- Can view and request rewards
- Can view leaderboard and active activities
- Can view personal progress summary

Similarly when the admin logs in the app, it will land on the home page, along with that  can navigate to admin page and can perform following fuctions:
- Can create, update and delete activities and rewards
- Can add/remove rewards of individual users
- Can create new voucher codes for activities and rewards


**Connectors**

Incentives app is using the following connectors: 

- SharePoint to save and read data from a SharePoint list
- Office 365 Groups to read group member list
- Office 365 Users to read user profile information

There are two types of user roles for the underlying SharePoint site:

- App Owners: App owners will create the SharePoint list and provide appropriate access to users.
- App Members: All users who use the app will be app members and be able to perform read/write operations on the SharePoint lists.
