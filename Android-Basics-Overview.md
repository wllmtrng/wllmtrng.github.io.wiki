## SDK Versions
Prior to Android Studio, to specify target and minimum SDK version, editing the `AndroidManifest.xml` file under `app/manifests` was the method:
```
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
```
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
<div><a href="RelativeLayoutExample"><img src="https://raw.githubusercontent.com/wllmtrng/wllmtrng.github.io/images/Android_Basics_Overview/RelativeLayoutExample.png" align="left" height="656" width="370"></a></div>

References
* [Android Tutorial for Beginners Part 1](http://www.raywenderlich.com/78574/android-tutorial-for-beginners-part-1)
* [RelativeLayout example](http://www.mkyong.com/android/android-relativelayout-example/)
* [Android Tutorial for Beginners Part 2](http://www.raywenderlich.com/78576/android-tutorial-for-beginners-part-2)
* [Android Tutorial for Beginners Part 3](http://www.raywenderlich.com/78578/android-tutorial-for-beginners-part-3)
