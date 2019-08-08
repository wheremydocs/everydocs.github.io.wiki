# Roles
1. `Guest `- person that not authenticated in the app
2. `User `- regular person that authenticated in the app
3. Premium User - person that support project and has additional privileges in the app
4. `Admin `- person that authenticated in app and can manage the app and analyze it usage

# Use Cases
## All Actors
* `Contact with administration using special form or e-mail`
* `View FAQ and user guide`
* `View information about product an creator`
* View all news and comments regarding application
* View shared docs (limited time (?), limited user(s) (?))
## Guest
* `Sign up` - use e-mail/password, `google`, dropbox and other ways to register in the application
* `Log in` - use e-mail/password, `google`, dropbox and other ways to authenticate in the application
* `Reset password` - in case if guest forgot password
## User
* `Logout `- remove all auth tokens
* `View documents list` - list of all documents, sorted, grouped
* `Filter list` - find list by some criteria (more or `less `complex)
* Fast edit document - fastly remove doc or change category or react on notification right on the list
* Mass select and edit - remove, move to category, add notification
* `View Document` - Open document page and view photos and properties
* `Add/Edit Document`
  * `add/remove photos`
  * `add/remove tags`
  * manage actions
  * `edit category`
  * edit other fields (?)
* view list of all notifications
  * postpone
  * remove
  * react
* Add/edit(only yours) comments to the news
* `Change profile info` (`photo`, `name`, `phone`, 2fa, notification settings)
## Premium User
* All features that User has
* Hide all ads
* Unlimited amount of documents
* Support priority
* push notifications
## Admin
* `Manage all users`
  * `block/unblock`
  * manage profile info
  * manage premium functionality access
* View statistic of app usage
* Post news and manage comments
* Modify system settings (?)
* View audit

# Other
1. App should be able to change premium politic in future with backward compatibility for all users that exists on that moment
2. Ads should not be annoying
3. For now all photos will be stored only as links to external cloud like google photo, dropbox, apple(?)...

