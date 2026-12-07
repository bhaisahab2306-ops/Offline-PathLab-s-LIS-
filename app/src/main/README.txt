PathLis Android launcher icon resources

1. Copy the res folder from this package into your app module: app/src/main/res/
   Merge folders if Android Studio asks; do not delete existing resources.
2. In app/src/main/AndroidManifest.xml, inside <application>, set:
   android:icon="@mipmap/ic_launcher"
   android:roundIcon="@mipmap/ic_launcher_round"
3. Keep the existing application label and other manifest settings unchanged.
4. Build a new APK and install/update it.

This changes the installed app launcher icon only. It does not change the PDF report logo or in-app screens.
