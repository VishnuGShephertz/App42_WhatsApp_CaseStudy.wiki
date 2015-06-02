
This is a most important aspect of this application.In this section we are going to cover these following topic.All the necessary code in ChatActivity.java file.


* Loading all previous messages.
* Message Creation
* Sending message to a Group.
* Receive message on Group and parse it.


### Loading all previous messages
Whenever Chat screen loaded, we have to fetch all previous messages from database and have to show the on UI Screen


``javaMethod
DBChannel.fetchGroupMessages(group.getGroupId(), this,
                        ChatActivity.this);
       adapter = new GroupMessageAdapter(ChatActivity.this);
           //ArrayList<App42Message> appMessages
        adapter.setData(appMessages);
        listView.setAdapter(adapter);

``javaMethodEnd

###    Message Creation
When player clicks on send button message is created and simultaneously added in database and sent to a group.You can also send image message from your gallery.

``javaMethod
//Text Message Creation
GroupMessage groupMessage = new GroupMessage(group.getGroupId(),
                group.getGroupName(), App42ChatApplication.getUserId(),
                message, MessageType.Text, App42ChatApplication.getUserId());
//Image Message Creation   
GroupMessage groupMessage = new GroupMessage(group.getGroupId(),
                group.getGroupName(), App42ChatApplication.getUserId(),
                picturePath, MessageType.Image,
                App42ChatApplication.getUserId());


``javaMethodEnd

### Sending message to Group
You can sent above message by following function as well to update to local database as well.


``javaMethod

//Sending message to a Group
PushChannel.sendMessageToGroup(groupMessage.getMessageJson()
                    .toString(), group.getGroupId());


// Insert message in databases
DBHelper.instance(this).insertGroupMessage(groupMessage);

``javaMethodEnd

### Updating the Chat Ui
Whenever we sent a message we also have to update chat UI simply calling.
.

``javaMethod

adapter.add(groupMessage);
adapter.notifyDataSetChanged();

``javaMethodEnd

### Receiving message
Whenever any notification is received from GCM via App42 it comes in App42GCMService.java file, based on message event you have to parse it and save it on local database.


``javaMethod
App42Message appMessage = new GroupMessage(messageJson);
String senderName = DBHelper.instance(this).getDisplayNameByUserId(
                    messageJson.optString(SenderId));
String groupName = grpMessage.getGroupName();
    String title = groupName + "   " + senderName;
 DBHelper.instance(this).insertGroupMessage(
                            (GroupMessage) appMessage);


``javaMethodEnd
