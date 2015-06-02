# 1. Login Management :


## Login with Contact No :

 Whenever user launch application first time, application launches SignInActivity. on Which user has to register on App42 console using push Notification API.
           Here requires two fields
* Country Code
* Mobile No

###  GCM Registration :
 When application is launched first time, device registered it self on GCM (Google Cloud Messaging) and receives a device Registration Id from there. and save it in local preferences for further use.

``javaMethod
//Written in onStart() of SiginInActivity
if (App42GCMManager.isPlayServiceAvailable(this)) {
            App42GCMManager.registerOnGCM();
        } else {
            Logger.i("No valid Google Play Services APK found.");
        }
    }
  public static void storeRegistrationId(Context context, String regId) {
        final SharedPreferences prefs = getGCMPreferences(context);
        int appVersion = getAppVersion(context);
        Logger.i("Saving regId on app version " + appVersion);
        SharedPreferences.Editor editor = prefs.edit();
        editor.putString(KeyRegId, regId);
        editor.putInt(KeyAppVersion, appVersion);
        editor.commit();
    }
``javaMethodEnd

###  App42 Registration : 

Once GCM Registration is finished. Device has to store its GCM registration Id with its Unique Contact-No on AppHQ using Push Notification API.

``javaMethod

private void registerOnApp42(final String userName, String deviceToeken) {
        new PushNotificationService().storeDeviceToken(userName,
                deviceToeken, new App42CallBack() {
                    @Override
                    public void onSuccess(Object arg0) {
                        App42Response response = (App42Response) arg0;
                                                                               App42GCMManager.storeApp42Success(userName);
                        onRegistrationSuccess();
                    }
                    @Override
                    public void onException(Exception arg0) {
                        // TODO Auto-generated method stub
                        onError(arg0.getMessage());
                    }
                });
    }

``javaMethodEnd

# Profile Management :

Once user will successfully register itself on AppHQ using Push Notification Service.
User need to maintain its profile as well.User can also edit its profile.All the stuff related to back end written in App42MessangerService.java file.User profile also save in local preferences as well.

Profile contains 

* Display Name
* Profile Pic
* Status

### Creating Profile using Storage : 

``javaMethod
public static void updateUserProfile(final String profileIconUri,
            final String userStatus, final String userId) throws JSONException {
        JSONObject jsonData = new JSONObject();
        jsonData.put(AppConstants.Status, userStatus);
        jsonData.put(AppConstants.PicUri, profileIconUri);
        jsonData.put(AppConstants.UserId, userId);
        new StorageService().updateDocumentByKeyValue(AppConstants.DBName,
                AppConstants.CollectionName, AppConstants.UserId, userId,
                jsonData, new App42CallBack() {
                    @Override
                    public void onSuccess(Object arg0) {
                        // TODO Auto-generated method stub
                    }
                    @Override
                    public void onException(Exception arg0) {
                        // TODO Auto-generated method stub
                    }
                });
    }

``javaMethodEnd

### Updating User Profile using Storage :

``javaMethod

public static void updateUserProfile(final String profileIconUri,
            final String userStatus, final String userId) throws JSONException {
        JSONObject jsonData = new JSONObject();
        jsonData.put(AppConstants.Status, userStatus);
        jsonData.put(AppConstants.PicUri, profileIconUri);
        jsonData.put(AppConstants.UserId, userId);
        new StorageService().updateDocumentByKeyValue(AppConstants.DBName,
                AppConstants.CollectionName, AppConstants.UserId, userId,
                jsonData, new App42CallBack() {
                    @Override
                    public void onSuccess(Object arg0) {
                        // TODO Auto-generated method stub
                    }
                    @Override
                    public void onException(Exception arg0) {
                        // TODO Auto-generated method stub
                    }
                });
    }

``javaMethodEnd