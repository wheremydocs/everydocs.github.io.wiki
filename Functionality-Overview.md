# Roles
1. Guest - person that not authenticated in the app
2. User - regular person that authenticated in the app
3. Premium User - person that support project and has additional privileges in the app
4. Admin - person that authenticated in app and can manage the app and analyze it usage

# Use Cases
## All
* Contact with administration using special form or e-mail
* View FAQ and user guide
* View information about product an creator
* View all news and comments regarding application
## Guest
* Sign up - use e-mail/password, google, dropbox and other ways to register in the application
* Log in - use e-mail/password, google, dropbox and other ways to authenticate in the application
* Reset password - in case if guest forgot password
## User
* Logout - remove all auth tokens
* View documents list - list of all documents, sorted, grouped
* Filter list - find sublist by some criterias
* Fast edit document - fastly remove doc or change category or react on notification
* Mass select and edit - remove, move to category, add notification
* View Document - Open document page and view photos and properties
* Add/Edit Document
  * add/remove photos
  * add/remove tags
  * manage actions
  * edit category
  * edit other fields
* view list of all notifications
  * postpone
  * remove
  * react
* Add/edit comments to the news
## Premium User
* All features that User has
* Hide all ads
* Unlimited amount of documents
* Support priority
## Admin
* Manage all users
  * block/unblock
  * manage profile info
  * manage premium functionality access
* View statistic of app usage
* Post news and manage comments
* Modify system settings (?)
* View audit

# Other
1. App should be able to change premium politic in future with backward compatibility for all users that exists on that moment
2. Ads should not be annoying

