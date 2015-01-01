## SDK Versions
Prior to Android Studio, to specify target and minimum SDK version, editing the `AndroidManifest.xml` file under `app/manifests` was the method:
```xml
<uses-sdk
android:targetSdkVersion="21"
android:minSdkVersion="16" />
```
In order to compile for multiple targets, the `AndroidManifest.xml` file would have to be changed accordingly. With Android Studio's incorporation of Gradle Build Toolkit, multiple versions of an App can be created by editing the Gradle build scripts.

## XML Layout Basics
`layout_width` and `layout_height` take values of several forms:
* `wrap_content`: This constant value specifies that the view will be just large enough to fit whatever is inside it, whether that’s an image, text or child view.
* `match_parent`: This constant sets the view to be as big as its parent.
* Explicit values: You could set the dimension to a specific number of pixels (Ex: 5px), but it is usually wiser to use density independent pixels (Ex: 5dp). A dp is a pixel on a “medium-density” (mdpi) device, and the number of actual pixels automatically scales for devices designated as low-density (ldpi), high-density (hdpi), extra-high-density (xhdpi), etc.

### Relative Layouts
Holds a bunch of child views and positions them in relation to each other.
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent" >

    <Button
        android:id="@+id/btnButton1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Button 1"/>

    <Button
        android:id="@+id/btnButton2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Button 2"
        android:layout_toRightOf="@+id/btnButton1"/>

    <Button
        android:id="@+id/btnButton3"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Button 3"
        android:layout_below="@+id/btnButton1"/>

    <TextView
        android:id="@+id/textView1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_below="@+id/btnButton3"
        android:layout_marginTop="94dp"
        android:text="User :"
        android:textAppearance="?android:attr/textAppearanceLarge" />

    <EditText
        android:id="@+id/editText1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentRight="true"
        android:layout_alignTop="@+id/textView1"
        android:layout_toRightOf="@+id/btnButton3" />

    <Button
        android:id="@+id/btnSubmit"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentRight="true"
        android:layout_below="@+id/editText1"
        android:text="Submit" />

</RelativeLayout>
```
![https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/RelativeLayoutExample.png](https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/RelativeLayoutExample.png)

### LinearLayouts
Lines up children in either `horizontal` or `vertical` orientation.
* `layout_weight`: Expands the view to a proportion of its parents so the parent weight is the sum of all child view widgets.
* `layout_gravity`: Sets horizontal and vertical positions within the parent. Example values: `left`, `right`, `center_vertical`, etc. Previous values can be assigned like this: `top|center_horizontal`.
* `gravity`: For content within the view itself. Example values: `left`, `right`, and `center`.
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:orientation="horizontal" >

    <Button
        android:id="@+id/button1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Button 1" />

    <Button
        android:id="@+id/button2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Button 2" />

    <Button
        android:id="@+id/button3"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Button 3"
        android:layout_weight="1"/>

</LinearLayout>
```
![https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/LinearLayoutExample.png](https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/LinearLayoutExample.png)

### TextView
Example for setting a TextView in Java:

Main Activity File:
```java
public class MainActivity extends ActionBarActivity {

    TextView mainTextView;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 1. Access the TextView defined in layout XML
        // and then set its text
        mainTextView = (TextView) findViewById(R.id.main_textview);
        mainTextView.setText("Set in Java!");
    }
}
```
Layout File:
```xml
    <TextView
        android:id="@+id/main_textview"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginLeft="20dp"
        android:layout_marginTop="20dp"
        android:text="@string/textview"/>
```

### Buttons and Listeners
####Button Example:

Layout File:
```xml
<!-- Set OnClickListener to trigger results when pressed -->
<Button
    android:id="@+id/main_button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_marginTop="20dp"
    android:layout_marginLeft="20dp"
    android:text="@string/button" />
```

Activity File:
```java
    Button mainButton;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        mainButton = (Button)findViewById(R.id.main_button);
        mainButton.setOnClickListener(this);
    }

    @Override
    public void onClick(View v) {
        mainTextView.setText("Button Pressed");
    }
```

### Visuals
```xml
    <!-- Shows an image from your drawable resources -->
    <ImageView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="20dp"
        android:layout_marginLeft="20dp"
        android:src="@drawable/ic_launcher" />
```

### Involving the Keyboard
Get user input by using EditText.

Layout File:
```xml
<!-- Displays keyboard when touched -->
<EditText
    android:id="@+id/main_edittext"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_marginTop="20dp"
    android:layout_marginLeft="20dp"
    android:hint="@string/hint" />
```

The special attribute `hint` is used as a placeholder in the input field. The app will overwrite it once the user starts typing.

`strings.xml`:
```xml
<string name="hint">A Name</string>
```

Activity File:
```java
    TextView mainTextView;
    Button mainButton;
    EditText mainEditText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 1. Access the TextView defined in layout XML
        // and then set its text
        mainTextView = (TextView)findViewById(R.id.main_textview);
        mainTextView.setText("Set in Java!");

        mainButton = (Button)findViewById(R.id.main_button);
        mainButton.setOnClickListener(this);

        mainEditText = (EditText)findViewById(R.id.main_edittext);

    }

    @Override
    public void onClick(View v) {
        // Take what was typed into the EditText
        // and use in TextView
        mainTextView.setText(mainEditText.getText().toString()
                + " is learning Android development!");
    }
```

### ListView
Visualizes a list of items.

Layout File:
```xml
    <!-- List whose dataset is defined in code with an adapter -->
    <!-- Fills as much space as possible when layout_weight="1" is used -->
    <ListView
        android:id="@+id/main_listview"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:layout_marginTop="20dp" />
```

Activity File:
```java
public class MainActivity extends ActionBarActivity implements View.OnClickListener {

    TextView mainTextView;
    Button mainButton;
    EditText mainEditText;
    ListView mainListView;
    ArrayAdapter mArrayAdapter;
    ArrayList mNameList = new ArrayList();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 1. Access the TextView defined in layout XML
        // and then set its text
        mainTextView = (TextView)findViewById(R.id.main_textview);
        mainTextView.setText("Set in Java!");

        mainButton = (Button)findViewById(R.id.main_button);
        mainButton.setOnClickListener(this);

        mainEditText = (EditText)findViewById(R.id.main_edittext);

        // 4. Access the ListView
        mainListView = (ListView) findViewById(R.id.main_listview);

        // Create an ArrayAdapter for the ListView
        mArrayAdapter = new ArrayAdapter<String>(this,
                        android.R.layout.simple_list_item_1,
                        mNameList);

        // Set the ListView to use the ArrayAdapter
        mainListView.setAdapter(mArrayAdapter);

    }

    @Override
    public void onClick(View v) {
        // Take what was typed into the EditText
        // and use in TextView
        mainTextView.setText(mainEditText.getText().toString()
                + " is learning Android development!");

        // Also add that value to the list shown in the ListView
        mNameList.add(mainEditText.getText().toString());
        mArrayAdapter.notifyDataSetChanged();
    }
}
```

For the new variable declarations:
```java
ListView mainListView;
ArrayAdapter mArrayAdapter;
ArrayList mNameList = new ArrayList();
```
`mArrayAdapter is an example of an `adapter`, which sits between the `ListView` and the data it needs. `mNameList` is the data source the adapter binds to.

The snippet of code supplying `mainListView` the data source `mArrayAdapter`:
```java
        // 4. Access the ListView
        mainListView = (ListView) findViewById(R.id.main_listview);

        // Create an ArrayAdapter for the ListView
        mArrayAdapter = new ArrayAdapter<String>(this,
                        android.R.layout.simple_list_item_1,
                        mNameList);

        // Set the ListView to use the ArrayAdapter
        mainListView.setAdapter(mArrayAdapter);
```
In here, the `mArrayAdapter` is instantiated with an interesting argument, `android.R.layout.simple_list_item_1`, which exists for convenience. `simple_list_item_1` is a `TextView` XML object used for displaying a single string per `ListView` item.

Here is what the example looks like:

![https://github.com/wllmtrng/wllmtrng.github.io/blob/images/Android_Basics_Overview/listview.png](https://github.com/wllmtrng/wllmtrng.github.io/blob/images/Android_Basics_Overview/listview.png)

`simple_list_item_2` also exists, which is generally used like this:

![https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/simple_list_item_2.png](https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/simple_list_item_2.png)

### Detecting List Selections
To detect list selections, the `MainActivity` needs to implement the `AdapterView.OnItemClickListener` interface.
```java
public class MainActivity extends ActionBarActivity implements View.OnClickListener, AdapterView.OnItemClickListener {
```

Use the IDE to automatically implement the required methods for the interface, which will create an empty method called `onItemClick`.

At the end of `onCreate`, add:
```java
// 5. Set this activity to react to list items being pressed
mainListView.setOnItemClickListener(this);
```

To demonstrate the functionality of clicking the `ListView` item:
```java
@Override
public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
 
    // Log the item's position and contents
    // to the console in Debug
    Log.d("omg android", position + ": " + mNameList.get(position));
}
```

### The Action Bar
To demonstrate the usage of the Action Bar, the sharing feature will be added to the action bar to get something like this:

![https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/share-480x211.png](https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/share-480x211.png)

First, add the `ShareActionProvider` to the Action Bar by editing `res/menu/menu_main.xml` to look like this:
```xml
<!-- Defines the menu item that will appear on the Action Bar in MainActivity -->
<menu xmlns:android="http://schemas.android.com/apk/res/android"
      xmlns:omgandroid="http://schemas.android.com/apk/res-auto">
    <!-- Share item -->
    <item
        android:id="@+id/menu_item_share"
        android:title="Share"
        omgandroid:showAsAction="ifRoom"
        omgandroid:actionProviderClass= "android.support.v7.widget.ShareActionProvider" />
</menu>
```

In the main activity file add the `ShareActionProvider` with the rest of the variables:
```java
ShareActionProvider mShareActionProvider;
```

When importing `ShareActionProvider`, make sure to import the v7 class:
```java
import android.support.v7.widget.ShareActionProvider;
```

Then, add the following two methods to the class:

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
 
    // Inflate the menu.
    // Adds items to the action bar if it is present.
    getMenuInflater().inflate(R.menu.menu_main, menu);
 
    // Access the Share Item defined in menu XML
    MenuItem shareItem = menu.findItem(R.id.menu_item_share);
 
    // Access the object responsible for
    // putting together the sharing submenu
    if (shareItem != null) {
        mShareActionProvider = (ShareActionProvider) MenuItemCompat.getActionProvider(shareItem);
    }
 
    // Create an Intent to share your content
    setShareIntent();
 
    return true;
}
 
private void setShareIntent() {
 
    if (mShareActionProvider != null) {
 
        // create an Intent with the contents of the TextView
        Intent shareIntent = new Intent(Intent.ACTION_SEND);
        shareIntent.setType("text/plain");
        shareIntent.putExtra(Intent.EXTRA_SUBJECT, "Android Development");
        shareIntent.putExtra(Intent.EXTRA_TEXT, mainTextView.getText());
 
        // Make sure the provider knows
        // it should work with that Intent
        mShareActionProvider.setShareIntent(shareIntent);
    }
}
```

At the end of onClick add:
```java
// 6. The text you'd like to share has changed,
// and you need to update
setShareIntent();
```

## Data Persistence
One option on Android to have data persistence is `SharedPreferences`, which stores data in key-value pairs.

Continuing from the previous example, add the following to the `MainActivity` class:
```java
private static final String PREFS = "prefs";
private static final String PREF_NAME = "name";
SharedPreferences mSharedPreferences;
```

`PREFS` will be the name of the `SharedPreferences` identifier, with `PREF_NAME` being the key to use.

At the end of `onCreate` add:

```java
// Greet the user, or ask for their name if new
displayWelcome();
```

Implement the new method:
```java
   private void displayWelcome() {
        // Access the device's key-value storage
        mSharedPreferences = getSharedPreferences(PREFS, MODE_PRIVATE);

        // Read the user's name,
        // or an empty string if nothing found
        String name = mSharedPreferences.getString(PREF_NAME, "");

        if (name.length() > 0) {

            // If the name is valid, display a Toast welcoming them
            Toast.makeText(this, "Welcome back, " + name + "!", Toast.LENGTH_LONG).show();
        }
        else {

            // otherwise, show a dialog to ask for their name
            AlertDialog.Builder alert = new AlertDialog.Builder(this);
            alert.setTitle("Hello!");
            alert.setMessage("What is your name?");

            // Create EditText for entry
            final EditText input = new EditText(this);
            alert.setView(input);

            // Make an "OK" button to save the name
            alert.setPositiveButton("OK", new DialogInterface.OnClickListener() {

                public void onClick(DialogInterface dialog, int whichButton) {

                    // Grab the EditText's input
                    String inputName = input.getText().toString();

                    // Put it into memory (don't forget to commit!)
                    SharedPreferences.Editor e = mSharedPreferences.edit();
                    e.putString(PREF_NAME, inputName);
                    e.commit();

                    // Welcome the new user
                    Toast.makeText(getApplicationContext(), "Welcome, " + inputName + "!", Toast.LENGTH_LONG).show();
                }
            });

            // Make a "Cancel" button
            // that simply dismisses the alert
            alert.setNegativeButton("Cancel", new DialogInterface.OnClickListener() {

                public void onClick(DialogInterface dialog, int whichButton) {}
            });

            alert.show();
        }
    }
```

Here is what the Toast Dialog looks like:
![https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/android-studio-dialog.png](https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/android-studio-dialog.png)
##References
* [Android Tutorial for Beginners Part 1](http://www.raywenderlich.com/78574/android-tutorial-for-beginners-part-1)
* [Android Tutorial for Beginners Part 2](http://www.raywenderlich.com/78576/android-tutorial-for-beginners-part-2)
* [RelativeLayout example](http://www.mkyong.com/android/android-relativelayout-example/)
* [LinearLayout example](http://www.mkyong.com/android/android-linearlayout-example/)
* [Android Tutorial for Beginners Part 3](http://www.raywenderlich.com/78578/android-tutorial-for-beginners-part-3)