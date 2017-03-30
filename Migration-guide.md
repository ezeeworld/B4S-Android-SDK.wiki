Migration guide
===============

Please refer to each individual version step when migrating to a newer SDK. .x release typically require a small update such as changed manifest definitions, while .x.x releases may rename or move a method or constant too.

The [[main integration document|Integration-guide]] always describes the most up-to-date integration requirements.

## Upgrade to 2.2.0

The APP-ID should now be set in your application Manifest. The previous installation method is now deprecated. This process is detailed in the installation documentation.
We are now using the version 2.2.0 of retrofit.

## Upgrade to 1.8.4

No changes required.

## Upgrade to 1.8.3

No code changes required. The minimum SDK level is now set to 10, so applications targeting Android 2.3 can include the library without the need to an `overrideLibrary` attribute in their `<uses-sdk />` manifest declaration.

## Upgrade to 1.8.2

No changes required.

## Upgrade to 1.8.1

The deep linking strategy can now optionally be changed. While the default delivery to the launcher Activity in a new task remains unchanged, three strategies are now available:

- `LaunchActivityClearTask` - (Default) Deep links are delivered to your launch Activity, and always in a new task (with an Activity restart)
- `LaunchActivityDirect` - Deep links are delivered to your launch Activity; if this is already running the Intent is delivered directly to your `onNewIntent` lifecycle method
- `BroadcastReceiver` - Deep links are broadcasted with a `com.ezeeworld.b4s.android.sdk.notifications.DEEP_LINK` Intent action type

Please refer to the [[deep linking section|Integration-guide#deep-linking]] in the main integration document for implementation details.

## Upgrade to 1.8.0

A Play Services support library was added in case you want to upgrade to the Play Services 8.4. Just use the `b4s-android-sdk-playservices840.aar` or -`.jar` file instead of the existing `playservicesXXX` variant.

The Retrofit dependency was updated to incorporate stability changes and be compatible with apps that still use Retrofit 1.X. Make sure your dependency looks like:

```gradle
dependencies {
    compile 'com.squareup.retrofit2:retrofit:2.0.0-beta3'
    compile 'com.squareup.retrofit2:converter-jackson:2.0.0-beta3'
    ...
}
```

Local logging was changed from a level-based to a feature-based distinction. To enable logging, now use the `B4SSetting.setShouldLogScan(boolean)` and `B4SSetting.setShouldLogMatching(boolean)` methods instead of `setShouldLogDebug` and `setShouldLogVerbose`. Scanning-related logs are reported using the `B4SSCN` tag, which campaign matching logs are still using the `B4S` tag. For example, to get all logs, use `adb logcat -s B4SSCN:* B4S:*` or to only get info and higher priority logs about campaign matching you can use `adb logcat -s B4S:I`.

## Upgrade to 1.7.0

The dependencies were updated for stability and additional functionality. Note that there is now an additional `cupboard` dependency. For Eclipse builds, the required jar files can be found in the `/sample-eclipse/libs` folder. For Gradle builds, ensure you refer to the correct versions:

```gradle
dependencies {
    compile 'nl.qbusict:cupboard:2.1.4'
    compile 'de.greenrobot:eventbus:2.4.0'
    compile 'com.squareup.retrofit:retrofit:2.0.0-beta2'
    compile 'com.squareup.retrofit:converter-jackson:2.0.0-beta2'
    ...
}
```

## Upgrade to 1.6.1

When using the .JAR release with manual declarations in your `AndroidManifest.xml`, ensure that the GCM `permission` and `uses-permission` include your unique package name (instead of the placeholder `<YOUR-PACKAGE-NAME>`):
```
   <permission
      android:name="<YOUR-PACKAGE-NAME>.permission.C2D_MESSAGE"
      android:protectionLevel="signature" />
   <uses-permission android:name="<YOUR-PACKAGE-NAME>.permission.C2D_MESSAGE" />
````
The .AAR version (with Gradle) automatically injects the proper application id in the permission name, starting with this release.

## Upgrade to 1.6.0

The SDK was split into a core part and a connection part specific to the Play Services library that the application wants to use. This allows, for example, to stay at Play Services 6.5 while still upgrading to the latest B4S version.

Secondly, the SDK is now also released in .AAR format, next to the existing .JAR format. When Gradle is used as build system, it is strongly recommended to use the .AAR format as it no longer requires manually declaring B4S services in the Android Manifest.

To upgrade **using Eclipse**, please ensure that the library dependencies are updated (refer to [the sample project `/libs` folder](https://github.com/ezeeworld/B4S-Android-SDK/tree/master/sample-eclipse/libs) for the full list). Then, from the [`/sdk/jar` release folder](https://github.com/ezeeworld/B4S-Android-SDK/tree/master/sdk/jar), add the latest `b4s-android-sdk.jar` file as well as the `b4s-android-sdk-playservicesXXX.jar` file. The version of the `-playservices` .JAR file should correspond to your Play Services version. For example, use `b4s-android-sdk-playservices650.jar` if you are at Play Services 6.5.X (v22).

To upgrade **using Gradle**, start by removing the B4S services (and activities and broadcast receivers) from your `AndroidManifest.xml`. Next, remove the `b4s-android-sdk.jar` from your `/libs` folder and replace it with the `b4s-android-sdk.aar` and  `b4s-android-sdk-playservicesXXX.aar` .AAR files from the [`/sdk/aar` release folder](https://github.com/ezeeworld/B4S-Android-SDK/tree/master/sdk/aar). The version of the `-playservices` .JAR file should correspond to your Play Services version. For example, use `b4s-android-sdk-playservices830.jar` if you are at Play Services 8.3 (v28). Finally, in your root `/build.gradle` file, ensure that the libs directory is added to the `repositories` list. This part now looks something like:
```groovy
allprojects {
    repositories {
        jcenter()
        flatDir{
            dirs 'libs'
        }
    }
}
```
Finally, in you applciations' `app/build.gradle` file, add the .AAR file dependencies, For example:
```groovy
    compile (name:'b4s-android-sdk', ext:'aar')
    compile (name:'b4s-android-sdk-playservices830', ext:'aar')
```
See the [`sample-gradle` sample project](https://github.com/ezeeworld/B4S-Android-SDK/tree/master/sample-gradle) for an up-to-date configuration which uses Play Services 8.3.

## Upgrade to 1.5.5

The Google Cloud Messaging (play-services-gcm) dependency is no longer a requirement if (and only if) push messaging is not used.

## Upgrade to 1.5.4

No changes required.

## Upgrade to 1.5.2

If multiple B4S apps are installed, the SDK will now automatically choose the most recent SDK version to scan for beacons. This requires additional intent filter definitions for the `MonitoringManager` service. Please ensure that it is defined as:

   ```xml
      <service
         android:name="com.ezeeworld.b4s.android.sdk.monitor.MonitoringManager"
         android:exported="true"
         tools:ignore="ExportedService">
         <intent-filter>
            <action android:name="com.ezeeworld.b4s.android.sdk.monitor.B4S_ENSURE_SCANNING" />
            <action android:name="com.ezeeworld.b4s.android.sdk.monitor.B4S_QUERY_SCHEDULE" />
            <action android:name="com.ezeeworld.b4s.android.sdk.monitor.B4S_SCHEDULE_RESULT" />
            <action android:name="com.ezeeworld.b4s.android.sdk.monitor.B4S_QUERY_VERSION" />
            <action android:name="com.ezeeworld.b4s.android.sdk.monitor.B4S_REPORT_VERSION" />
         </intent-filter>
      </service>
   ```

## Upgrade to 1.5.0

The dependencies were updated for better compatibility with recent Play Services and stability. For Eclipse builds, the required jar files can be found in the /sdk/libs folder. For Gradle builds, ensure you refer to the correct versions:

   ```gradle
   dependencies {
      compile 'de.greenrobot:eventbus:2.3.0'
      compile 'com.squareup.retrofit:retrofit:2.0.0-beta1'
      compile 'com.squareup.retrofit:converter-jackson:2.0.0-beta1'
      compile 'com.google.android.gms:play-services-location:8.1.0'
      compile 'com.google.android.gms:play-services-ads:8.1.0'
      compile "com.google.android.gms:play-services-gcm:8.1.0"
      compile fileTree(dir: 'libs', include: ['*.jar'])
   }
   ```

It is no longer necessary (nor should you) to extend from the `B4SNotificationActivity` or manage a `B4SNotificationPopup` manually. Please remove manual references to these class from your code. Not that, as part of this change, you DO have to supply your `Application` object to the `B4SSettings.init(Application, String)` method.

The deep linking intent extra field constants, such as `INTENT_TITLE` and `INTENT_ACTIONID`, were moved from the `MonitoringManager` to the `NotificationService` class.

The scanning service was updated for greater speed and reliability, especially on devices with poor Bluetooth hardware. The demo mode (which was exclusively used for testing) is deprecated so the `B4SSettings.setDemoMode(boolean)` was removed.

On Android 6.0 a new runtime permission system was introduced, and this is now natively supported. When the user has not (yet) given permissions for the `android.permission-group.LOCATION` group, the SDK will show a request pop-up. Note that no alerts (pop-ups) will be shown if location services or bluetooth are disabled, although this [may now be configured](https://github.com/ezeeworld/B4S-Android-SDK/blob/master/README.md#alert-for-requirements).

The `B4SSettings.storeCustomerFields()` method was slightly changed, as it is no longer needed to supply a location while a `userId` parameter was added.

## Upgrade to 1.4.5

[Push messaging support](https://github.com/ezeeworld/B4S-Android-SDK/blob/master/README.md#push-messaging) was added, for which a new `B4SSettings.setPushMessagingSenderId(String)` method was introduced. As part of the feature, the notification generation was moved and a new service declaration is required:

   ```xml
      <service
         android:name="com.ezeeworld.b4s.android.sdk.notifications.NotificationService"
         android:exported="false" />
   ```
For push messaging integration itself, please refer to the [full integration document](https://github.com/ezeeworld/B4S-Android-SDK/blob/master/README.md#configure-the-sdk).