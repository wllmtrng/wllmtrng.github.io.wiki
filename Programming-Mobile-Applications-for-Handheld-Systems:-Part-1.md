[https://class.coursera.org/androidpart1-001](https://class.coursera.org/androidpart1-001)

## Application Fundamentals and the Activity Class
* Activity
  * Primary Class for user interaction. Usually implements a single, focused task that the user can do.
* Service
  * Runs in the background to perform long-running operations to support interaction with remote processes.
* BroadcastReceiver
  * Component that listens for and responds to events. This is the subscriber in the publish/subscribe pattern.
  * Events are represented by the Intent class which are broadcasted. The BroadcastReceiver receives and responds to these events. 
* ContentProvider
  * Store and share data across applications.
  * Uses database-style interface
  * Handles interprocess communication
