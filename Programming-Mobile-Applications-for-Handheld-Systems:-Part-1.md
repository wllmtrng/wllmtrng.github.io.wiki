[https://class.coursera.org/androidpart1-001](https://class.coursera.org/androidpart1-001)

### Application Fundamentals and the Activity Class
* Activity
  * Primary Class for user interaction. Usually implements a single, focused task that the user can do.
* Service
  * Runs in the background to perform long-running operations to support interaction with remote processes.
* BroadcastReceiver
  * Component that listens for and responds to events. This is the subscriber in the publish/subscribe pattern.
  * Events are represented by the Intent class which are broadcasted. The BroadcastReceiver receives and responds to these events. 
* ContentProvider
  * Store and share data across applications.
  * Uses database-style interface.
  * Handles interprocess communication.


### Android User Interface Classes
* View Class
  * Key building block for the UI.
  * Occupy rectangular space on the screen.
  * Responsible for drawing themselves and for handling events.
  * Predefined Views
    * Button
      * Consists of text or an icon (or both) that communicates what action occurs when the user touches it.
    * ToggleButton
      * Displays checked/unchecked states as a button with a "light" indicator and by default accompanied with the text "ON" or "OFF".
    * CheckBox
      * A checkbox is a specific type of two-states button that can be checked or unchecked.
    * RatingBar
      * Shows a rating in the stars. the user can touch/drag or use arrow keys to set the rating when using the default size RatingBar.
    * AutoCompleteTextView
      * An editable text view that shows completion suggestions automatically while the user is typing.
  * Common View Operations
    * Set visibility: show or hide view.
    * Set checked state.
    * Set listeners
    * Set properties: opacity, background, rotation
    * Manage input focus: allow view to take focus, request focus
  * View Event Sources
    * User interaction
      * Touch
      * Keyboard/Trackball/D-Pad
    * System Control
      * Lifecycle changes
  * View Listener Interfaces
    * `OnClickListener.onClick()`: View has been clicked.
    * `OnLongClickListener.onLongClick()`: View has been pressed and held.



