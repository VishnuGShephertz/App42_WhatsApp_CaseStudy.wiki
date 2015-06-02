If you want to create such kind of application. They need some configuration that should be done before start working.

# 4.1 GCM Configurations

WhatsAPP kind of instant messaging apps are uses Push Notification features to send messages to a friend or in a group. It requires some prior GCM configuration that should be done before building such kind of application. here are some steps :
 *  Create a project and get your Project Id from [google developer console.](https://cloud.google.com/console/project) It would be available in **Overview **section of your created project.

*  Select your created project and click on APIs option in Google developer console and enable **Google Cloud Messaging for Android service**.
![Google Console1](http://cdn.shephertz.com/repository/files/760a0c04733f8d19bbec63cc5caebd585466ab0c2e63eed9219d601266a20eb9/becb106d07503960b65894daf5173485cf0b86f5/GoogleConsole1.png)

*  Click on *Credentials* from left menu -> Create New Key -> Server Key.
![Google Console2](http://cdn.shephertz.com/repository/files/760a0c04733f8d19bbec63cc5caebd585466ab0c2e63eed9219d601266a20eb9/207468c6be017d39e27f14523c20a12c97f4b70c/GoogleConsole2.png)

*  Keep *Accept requests from these server IP addresses* as blank and click on *Create* button
![Google Console3](http://cdn.shephertz.com/repository/files/760a0c04733f8d19bbec63cc5caebd585466ab0c2e63eed9219d601266a20eb9/402cdd49b03583e2bbf4cc5b6f60012ecefe0a3a/GoogleConsole3.png)

*  From [AppHQ](http://apphq.shephertz.com/) console click on Push Notification and select Android Settings in Settings option.
![Google Console4](http://cdn.shephertz.com/repository/files/760a0c04733f8d19bbec63cc5caebd585466ab0c2e63eed9219d601266a20eb9/652d3684cb84ece0fcd55ce351c54ed0f3d13da7/android_settings_newLayOut.png)

*  Select your app, Select the GCM under Provider section and copy server key under push key section which is generated in Google developer console in above step and submit it.

![Google Console5](http://cdn.shephertz.com/repository/files/760a0c04733f8d19bbec63cc5caebd585466ab0c2e63eed9219d601266a20eb9/be41779e1c572d47a4a24efc4f906e2aac05eadb/android_gcm_settings_newLayOut.png)

# 4.2 Project Configurations

### IDE Configurations
Now its time to configure your application with App42 Backend and GCM.Here are some necessary steps that you have to do.
Copy latest App42 jar file in libs folder.

1. If you are using Eclipse IDE :
                    > Add google_play_service as a library project.
                    > Also mark order and import option in buildPath of project.
1.  If you are using Android Studio :
                > Add google_play_service in build.gradle file.
                > Add App42 jar library in build.gradle file.

### Source configuration 

Now its time to make changes in source file for App42 and GCM integration.

* Put API and Secret key in AppConstants.java file. those you got from AppHq console when create application on our dashboard.
* Also Put Google Project No in AppConstants.java file which you got while GCM integration.
* App42 library Initialization that has been done in App42ChatApplication.java file.

``javaMethod
App42API.initialize(this, AppConstants.ApiKey, AppConstants.SecretKey);
        //For debugging logs
        App42Log.setDebug(true); 
``javaMethodEnd

### AndroidManifest.xml configuration 
1. **Add Permissions : **

``javaMethod
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.INTERNET" />
     <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.VIBRATE" />
     <uses-permission android:name="android.permission.WAKE_LOCK" />
    <permission
        android:name="com.example.app42messanger.permission.C2D_MESSAGE"
        android:protectionLevel="signature" />
    <uses-permission android:name="com.example.app42messanger.permission.C2D_MESSAGE" />    <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />

``javaMethodEnd

1. **Add Receivers: **

``javaMethod

 <receiver
            android:name="com.shephertz.app42.message.push.App42GCMReceiver"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
            <action android:name="com.google.android.c2dm.intent.RECEIVE" />
             <action android:name="com.google.android.c2dm.intent.REGISTRATION"/>
                           <!-- Your package name here -->
                <category android:name="com.example.app42messanger" />
            </intent-filter>
        </receiver>
  <receiver android:name="com.shephertz.app42.message.backgroud.tast.AlarmReceiver" >
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
                <action android:name="android.net.conn.CONNECTIVITY_CHANGE" />
                    <action android:name="android.net.wifi.WIFI_STATE_CHANGED" />                        </intent-filter>
        </receiver>
``javaMethodEnd


1. **Add Services: **

``javaMethod
<service android:name="com.shephertz.app42.message.push.App42GCMService" >
        </service>
<service android:name="com.shephertz.app42.message.backgroud.tast.ContactSysncService" />
``javaMethodEnd


1. **Add MetaData: **

``javaMethod
 <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />

``javaMethodEnd