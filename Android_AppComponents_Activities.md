#Activities
* An application component that provides a screen with which users can interact in order to do something, such as dial the phone, take a photo, send an email, or view a map. Each activity is given a window in which to draw its user interface.
* Activities can start another activity.
* When a new activity starts, it is pushed onto the back stack and takes user focus. When the user is done with the current activity and presses the back button, it is popped of the stack (and destroyed) and the previous activity resumes.

## Creating an Activity
* Subclass either Activity or ActionBarActivity. For API levels below 11, there doesn't exist an ActionBar class so ActionBarActivity was introduced as a part of the Support Library to give ActionBar functionality.

## References
* [Difference Between Activity and ActionBarActivity](http://stackoverflow.com/questions/23089547/difference-between-activity-actionbaractivity)