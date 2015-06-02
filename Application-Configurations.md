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

