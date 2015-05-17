[https://class.coursera.org/androidpart1-003](https://class.coursera.org/androidpart1-003)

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
  * Displaying Views
    * Views are organized in a tree.
    * Displaying has multiple steps:
      1. Measure - Get dimensions of the view by calling `onMeasure()`. Determines the size of the view and its children.
      2. Layout - Position each view by calling `onLayout()`. Assigns a size and position to all its children.
      3. Draw - Draw each view by calling `onDraw()`
  * Handling View Events
    * When creating custom views there are events that should be overridden.
      * `onFocusChanged()`
      * `onKeyUp(), onKeyDown()`
      * `onWindowVisibilityChanged()`
* ViewGroup
  * A ViewGroup is a invisible view that can contain other child Views. 
  * Used for grouping and organizing a set of views.
  * Also a base class for view containers and layouts.
  * Predefined ViewGroups
    * RadioGroup
      * A ViewGroup containing a set of radio buttons. Only one button can be selected at any one instant.
    * TimePicker
      * Allows user to select a time.
    * DatePicker
      * Allows user to select a date.
    * WebView
      * Displays webpages.
    * MapView
      * Displays maps and allows the user to interact with them.
* Adapters & AdapterViews
  * AdapterViews are views whose children and data are managed by an adapter.
  * Adapter manages the data and provides data views to the AdapterView.
  * AdapterView displays the data views.
  * ListView
    * AdapterView displaying a scrollable list of selectable items.
    * Items managed by a ListAdapter.
    * ListView can filter the list of items based on text input.
    * `addFooterView()`: Add a fixed view to appear at the bottom of the list.
    * `addHeaderView()`: Add a fixed view to appear at the top of the list.
  * Spinner
    * An AdapterView that provides a scrollable list of items.
    * User can select one item from the list
    * Items managed by a SpinnerAdapter
  * Gallery
    * A ViewGroup showing a horizontally scrolling list
    * Items managed by a SpinnerAdapter
* Layouts
  * A generic viewgroup that defines a structure for the views it contains.
  * LinearLayout
    * Child views arranged in a single horizontal or vertical row.
  * RelativeLayout
    * Child views are positioned relative to each other and to parent view.
  * TableLayout
    * Child views are arranged into rows and columns.
  * GridView
    * Child views arranged in a two-dimensional, scrollable grid.
* Menus and ActionBar
  * Activities support menus
  * Activities can
    * Add items to a menu.
    * Handle clicks on the menu items.
  * Menu Types
    * Options
      * Menu shown when user presses the menu button.
    * Context
      * View-specific menu shown when user touches and holds the view.
    * Submenu
      * A Menu activated when user touches a visible menu item.
    * Creating Menus
      * Define menu resource in XML File.
        * Store in res/menu/filename.xml.
      * Inflate menu resource using menu inflater in `onCreate()`
      * Handle item selection in appropriate `on...ItemsSelected()` methods.



    



