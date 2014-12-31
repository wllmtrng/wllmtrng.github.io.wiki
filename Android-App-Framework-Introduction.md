* The Android operating system is a multi-user Linux system in which each app is a different user.
* By default, the system assigns each app a unique Linux user ID (the ID is used only by the system and is unknown to the app). The system sets permissions for all the files in an app so the user ID assigned to that app can access them.
* Each process has its own virtual machine (VM), so an app's code runs in isolation from other apps.
* By default, every app runs in its own Linux process. Android starts the process when any of the app's components need to be executed, then shuts down the process when it's no longer needed or when the system must recover memory for other apps.

Ways for apps to share data:
* Possible to arrange for two apps to share the Linux user ID, in which case they are able to access each other's files. To conserve system resources, apps with the same user ID can also run in the same Linux process and share the same VM (the apps must also be signed with the same certificate).
* An app can request permission to access device data such as the user's contacts, SMS messages, SD card, camera, Bluetooth, etc. All app permissions must be granted by the user at install time.
## App Components

there are four types of app components:

**Activities**  
An _activity_ represents a single screen with a user interface. An activity is implemented as a subclass of `Activity`.

**Services**  
A _service_ is a component that runs in the background to perform long-running operations or to perform work for remote processes.

**Content providers**
A _content provider_ manages a shared set of app data. You can store the data in the file system, an SQLite database, on the web, or any other persistent storage location your app can access.

**Broadcast receivers**
A _broadcast receiver is a component that responds to the system-wide broadcast announcements. Many broadcasts originate from the system--for example, a broadcast announcing that the screen has turned off, the battery is low, or a picture was captured.



