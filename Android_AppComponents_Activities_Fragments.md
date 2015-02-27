# Fragments
A Fragment represents a behavior or a portion of user interface in an Activity. Can combine multiple fragments in a single activity to build multi-pane UI and reuse a fragment in multiple activities.

## Design Philosophy
Added in Android 3.0 (API level 11), to support more dynamic and flexible UI designs on large screens, such as tablets, since there's more room to combine and interchange UI components. By dividing the layout of an activity into fragments, you become able to modify the activity's appearance at runtime and preserve those changes in a back stack that's managed by the activity.

![http://developer.android.com/images/fundamentals/fragments.png](http://developer.android.com/images/fundamentals/fragments.png)
Figure 1. Example of how two UI modules defined by fragments can be combined into one activity for a tablet design, but separated for a handset.

![http://developer.android.com/images/fragment_lifecycle.png](http://developer.android.com/images/fragment_lifecycle.png)

Figure 2. Fragment Lifecycle
