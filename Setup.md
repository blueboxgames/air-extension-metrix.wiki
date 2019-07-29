# Adding extension
First add `ir.metrix.ane.ane` file into your native extensions directory.
To let your application include native extension add the line bellow to your `application.xml` file:

```xml
<extensions>
  <extensionID>ir.metrix.ane</extensionID>
  ...
</extensions>
```
Also include these from [Runtime prerequisites](https://github.com/blueboxgames/air-extension-metrix/wiki#runtime-prerequisites) if you don't already have them:
```xml
<extensionID>com.google.android.gms.play-services-base</extensionID>
<extensionID>com.marpies.ane.googleplayservices.analytics</extensionID>
<extensionID>com.google.code.gson.gson</extensionID>
```
## Android Manifest
For sending events and attributions you need to include these permissions in `manifestAdditions` tag:
```xml
<android>
  <manifestAdditions>
<![CDATA[
<manifest android:installLocation="auto">
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /> <!--optional-->
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /> <!--optional-->
  ...
</manifest>]]>
  </manifestAdditions>
</android>
```

Also include these information in manifest:
```xml
<android>
  <manifestAdditions>
<![CDATA[
<manifest android:installLocation="auto">
  <!-- Permissions -->
  ...
  <application android:enabled="true" >
    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
    <receiver
      android:name="ir.metrix.sdk.MetrixReferrerReceiver"
      android:permission="android.permission.INSTALL_PACKAGES"
      android:exported="true" >
      <intent-filter>
        <action android:name="com.android.vending.INSTALL_REFERRER" />
      </intent-filter>
    </receiver>
    ...
  </application>
</manifest>]]>
  </manifestAdditions>
</android>
```