From the library version 1.3 you will be able to add a custom view and show whatever you want, in addition to the basic dialog. Here you are a quick guide:

## Basic Usage
### 1. Create the layout
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:layout_width="match_parent"
    android:layout_height="match_parent">
    <TextView
        android:id="@+id/custom_text_view"
        android:text="This is a simple demonstration on how to add custom views to the MaterialStyledDialog"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />
    <Button
        android:id="@+id/custom_button"
        android:text="click to dismiss dialog"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />
</LinearLayout>
```

### 2. Inflate the layout in your activity
```Java
LayoutInflater inflater = (LayoutInflater) getSystemService(Context.LAYOUT_INFLATER_SERVICE);
View customView = inflater.inflate(R.layout.custom_view, null);

TextView customText = (TextView) customView.findViewById(R.id.custom_text_view);
Button dismissButton = (Button) customView.findViewById(R.id.custom_button);

...
```

### 3. Add the custom view to the dialog
```Java
new MaterialStyledDialog(this)
        .setDescription("What can we improve? Your feedback is always welcome.")
        .setCustomView(customView)
        // You can also show the custom view with some padding in DP (left, top, right, bottom)
        //.setCustomView(customView, 20, 20, 20, 0)
        .show();
```

### Example
<img src="https://cloud.githubusercontent.com/assets/2229658/13612889/06873074-e56a-11e5-8948-e0f5cc0121a9.png" height="400" />

### Notes
* You can customize the dialog with other [library customizations](https://github.com/javiersantos/MaterialStyledDialogs/blob/master/README.md#customizations-wiki).