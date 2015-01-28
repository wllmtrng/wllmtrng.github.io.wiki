#App Fundamentals
* The Android operating system is a multi-user Linux system in which each app is a different user.
* By default, the system assigns each app a unique Linux user ID (the ID is used only by the system and is unknown to the app). The system sets permissions for all the files in an app so the user ID assigned to that app can access them.
* Each process has its own virtual machine (VM), so an app's code runs in isolation from other apps.
* By default, every app runs in its own Linux process. Android starts the process when any of the app's components need to be executed, then shuts down the process when it's no longer needed or when the system must recover memory for other apps.
* An Android app supports multiple application entry points, rather than the traditional single entry `main()` approach.

Ways for apps to share data:
* Possible to arrange for two apps to share the Linux user ID, in which case they are able to access each other's files. To conserve system resources, apps with the same user ID can also run in the same Linux process and share the same VM (the apps must also be signed with the same certificate).
* An app can request permission to access device data such as the user's contacts, SMS messages, SD card, camera, Bluetooth, etc. All app permissions must be granted by the user at install time.

## App Components

There are four types of app components:

**Activities**  
An _activity_ represents a single screen with a user interface. An activity is implemented as a subclass of `Activity`.

**Services**  
A _service_ is a component that runs in the background to perform long-running operations or to perform work for remote processes.

**Content providers**
A _content provider_ manages a shared set of app data. You can store the data in the file system, an SQLite database, on the web, or any other persistent storage location your app can access.

**Broadcast receivers**
A _broadcast receiver_ is a component that responds to the system-wide broadcast announcements. Many broadcasts originate from the system--for example, a broadcast announcing that the screen has turned off, the battery is low, or a picture was captured.

### Activating Components
Activities, services, and broadcast receivers are activated by the `Intent` object. Intents bind individual components to each other at runtime.

For activities and services, an intent defines the action to perform (for example, to "view" or "send" something) and may specify the URI of the data to act on.

For broadcast receivers, the intent simply defines the announcement being broadcast (for example, to indicate the device battery is low.)

The other component type, content provider, is activated when targeted a request from a `ContentResolver`.

There are separate methods for activating each type of component:
* Start an activity by passing an `Intent` to `startActivity()` or `startActivityForResult()`
* You can start a service (or give new instructions to an ongoing service) by passing an `Intent` to `startService()`. Or you can bind to the service by passing an `Intent` to `bindService()`.
* You can initiate a broadcast by passing an `Intent` to methods like `sendBroadcast()`.
* You can perform a query to a content provider by calling `query()` on a `Contentresolver`.

## Manifest File
The Android system reads the `AndroidManifest.xml` file to find out what components exists in an application. Every app must declare all its components in this file, which must be at the root of the app project directory.

The manifest is responsible for:
* Identifying any user permissions the app requires, such as Internet access or read-access to the user's contacts.
* Declaring the minimum API Level required by the app, based on which APIs the app uses.
* Declaring hardware and software features used or required by the app, such as a camera, bluetooth services, or a multitouch screen.
* API libraries the app needs to be linked against (other than the Android framework APIs), such as the Google Maps library.
*  Declaring intent-filters for activities so that the Android system knows which activities can respond to which intents.

## App Resources
* Every resource that is included in an Android project will have a referenced resource ID generated. This can be used to reference the resource in code.
* One of the most important aspects of providing resources separate from source code is the ability to provide alternative resources for different device configurations.

## References
* [http://developer.android.com/guide/components/fundamentals.html](http://developer.android.com/guide/components/fundamentals.html)