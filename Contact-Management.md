Managing contact in application is a crucial thing and we have to sync them on phone contacts as well. This module contain following features.We have created a ContactManager.java Class that do all the necessary stuff required with this module.

* Read Phone Contacts
* Sync with AppHQ
* Contact Filtration
* Update Contacts in database
* Auto Contact refresher Service


### Read Phone Contacts :

In this section you have to read contact details from your phone contacts.We are retrieving name and mobile number from phone and also formatting the mobile number as well. You can see source code in ContactManager.java file.

``javaMethod
private  LinkedHashMap<String, String> getMyPhoneContacts(
            Context mContext) {
        LinkedHashMap<String, String> contactMap = new LinkedHashMap<String, String>();
        String[] mProjection = new String[] { Phone.DISPLAY_NAME, Phone.NUMBER };
        Cursor curPhoneContacts = mContext.getContentResolver().query(
                ContactsContract.CommonDataKinds.Phone.CONTENT_URI,
                mProjection, null, null, Phone.DISPLAY_NAME + " ASC");
        curPhoneContacts.moveToFirst();
        do {
            String    name = curPhoneContacts.getString(curPhoneContacts
                    .getColumnIndex(Contacts.DISPLAY_NAME));
            String    mobNumber = curPhoneContacts
                    .getString(curPhoneContacts
                            .getColumnIndex(ContactsContract.CommonDataKinds.Phone.NUMBER));
            String formattedNo = Utility.getFormattedNo(mobNumber);
            contactMap.put(formattedNo, name);
            Logger.i("Name : " + name + "   MobileNo :" + mobNumber);
        } while (curPhoneContacts.moveToNext());
        curPhoneContacts.close();
        return contactMap;
    }
``javaMethodEnd

### Sync with AppHQ
Once you retrieve your phone contacts you have to make a query on App42 Storage to retrieve contacts that can be filtered by your phone Contacts.In the response you get users profile:
* userId(Contact No)
* Status
* Pic Uri

``javaMethod

public static ArrayList<JSONDocument> loadApp42Contacts(
			JSONArray UserContacts) {
		Query q1 = QueryBuilder.build("userId", UserContacts, Operator.INLIST);
		Storage storageObj1 = new StorageService().findDocumentsByQuery(
				AppConstants.DBName, AppConstants.CollectionName, q1);
		System.out.println(storageObj1);
		return storageObj1.getJsonDocList();
	}

``javaMethodEnd

### Contact Filtration 
After fetching all profile from App42. you need to filter these profile with existing phone contacts you have read in step1.Here we are using creating App42User as described in Object model.

App42User fields are :
* userId
* name (from Phone Contact)
* picUri
* status
* lastMessage
* lastCommunicationTime

So in the filtration we retrieve userId and status from App42 and name from phone Contacts and create App42User object.
``javaMethod
private void updateMyContacts(ArrayList<JSONDocument> jsonDocList){
        final HashMap<String, AppUser> appUsersMap = new HashMap<String, AppUser>();
        final ArrayList<AppUser> myUserList = new ArrayList<AppUser>();
        for (JSONDocument userJsonDoc : jsonDocList) {
            try {
                JSONObject jsonData = new JSONObject(userJsonDoc.jsonDoc);
                Logger.i(jsonData);
                String userId = jsonData.getString(AppConstants.UserId);
                if (userId != null) {
                    String name = contactMap.get(userId);
                    if (name != null) {
                        AppUser appUser = new AppUser(userId, name,
                                jsonData.optString(AppConstants.PicUri, ""),
                                jsonData.optString(AppConstants.Status, ""));
                        appUsersMap.put(userId, appUser);
                        myUserList.add(appUser);
                    }
                }
            } catch (JSONException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
        }
        DBHelper.instance(mContext).insertAndUpdateUsers(appUsersMap);
    }
``javaMethodEnd

### Update Contacts in Database :

``javaMethod

Cursor dbCursor = dbInstance.rawQuery(
                QueryGenerator.getAllUserIdQuery(), null);
        if (dbCursor.getCount() > 0) {
            int noOfScorer = 0;
            dbCursor.moveToFirst();
            while ((!dbCursor.isAfterLast())
                    && noOfScorer < dbCursor.getCount()) {
                String userName = dbCursor.getString(0);
                noOfScorer++;
                AppUser appUser = appUsersMap.remove(userName);
                if (appUser != null) {
                    updateUserInfo(appUser);
                } else
                    insertUserInfo(appUser);
                dbCursor.moveToNext();
            }
        } else {
            insertInUsersInTable(appUsersMap);
        }

``javaMethodEnd


### Auto Contact refresher Service

n the same sequence there may be change new users are using this application and they can be in your contact list. So at a period of time we have to refresh our whole contact list again and repeat all above steps that are explained earlier.
           To achieve these kind of functionality we have to schedule alarms that refresh contacts in each every day.So here we have created AlarmReceiver and ContactSysncService.To use this we ar calling simply 
``javaMethod
WakefulIntentService.scheduleAlarms();

``javaMethodEnd

So after a day it refresh the contact list: following function do all n ecessary stuff written in ContactSysncService.java file.

  @Override
    protected void doWakefulWork(Intent intent) {
        int status = getConnectivityStatus(this);
        if (status == TypeNotConnected)
            return;
        App42API.initialize(this, AppConstants.ApiKey, AppConstants.SecretKey);
        new ContactManager(ContactSysncService.this).refreshContacts();
    }
