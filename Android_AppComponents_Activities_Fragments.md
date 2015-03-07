# Fragments
A Fragment represents a behavior or a portion of user interface in an Activity. Can combine multiple fragments in a single activity to build multi-pane UI and reuse a fragment in multiple activities.

## Design Philosophy
Added in Android 3.0 (API level 11), to support more dynamic and flexible UI designs on large screens, such as tablets, since there's more room to combine and interchange UI components. By dividing the layout of an activity into fragments, you become able to modify the activity's appearance at runtime and preserve those changes in a back stack that's managed by the activity.

![http://developer.android.com/images/fundamentals/fragments.png](http://developer.android.com/images/fundamentals/fragments.png)
Figure 1. Example of how two UI modules defined by fragments can be combined into one activity for a tablet design, but separated for a handset.

![http://developer.android.com/images/fragment_lifecycle.png](http://developer.android.com/images/fragment_lifecycle.png)

Figure 2. Fragment Lifecycle

## Adding a user interface
To provide a layout for a fragment, you must implement the `onCreateView()` callback method, which the Android system calls when it's time for the fragment to draw its layout. Your implementation of this method must return a `View` that is the root of your fragment's layout.

```java
public static class ExampleFragment extends Fragment {
  @Override
  public View onCreateView(layoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
    // Inflate the layout for this fragment
    return inflater.inflate(R.layout.example_fragment, container, false);
  }
}
```

The `container` parameter passed to `onCreateView()` is the parent `ViewGroup` (from the activity's layout) in which your fragment layout will be inserted.

The `inflate()` method takes three arguments:
* The resource ID of the layout you want to inflate.
* The `ViewGroup` to be parent of the inflated layout.
* A boolean indicating whether the inflated layout should be attached to the `ViewGroup` during inflation. In this case it is false because the system is already inserting the inflated layout into the `container`.


