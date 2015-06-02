**How Messaging will happens ?**

This is a most important aspect of this application.In this section we are going to cover these following topic.All the necessary code in ChatActivity.java file.

* Loading all previous messages.
* Message Creation
* Sending message to a friend.
* Receive message on friend side parse it.

### Loading all previous messages
Whenever Chat screen loaded, we have to fetch all previous messages from database and have to show the on UI Screen.

``javaMethod
  DBChannel.fetchFriendMessages(friend.getUserId(), this,
                        ChatActivity.this);
          adapter = new FriendMessageAdapter(ChatActivity.this);
           //ArrayList<App42Message> appMessages
        adapter.setData(appMessages);
        listView.setAdapter(adapter);
``javaMethodEnd

###    Message Creation
When player clicks on send button message is created and simultaneously added in database and sent to a friend.You can also send image message from your gallery.

``javaMethod
//Text Message Creation
FriendMessage friendMessage = new FriendMessage(
                App42ChatApplication.getUserId(), message, MessageType.Text);    
//Image Message Creation   
FriendMessage friendMessage = new FriendMessage(
                App42ChatApplication.getUserId(), picturePath,
                MessageType.Image);

``javaMethodEnd

### Sending message to friend
You can sent above message by following function as well to update to local database as well.

``javaMethod

//Sending message to a friend
PushChannel.sendMessageToFriend(friendMessage.getMessageJson()
                    .toString(), friend.getUserId());

// Insert message in databases
DBHelper.instance(this).insertMyMessage(friendMessage,
                friend.getUserId());

``javaMethodEnd

### Updating the Chat Ui
Whenever we sent a message we also have to update chat UI simply calling.

``javaMethod

adapter.add(friendMessage);
adapter.notifyDataSetChanged();

``javaMethodEnd

### Receiving message
Whenever any notification is received from GCM via App42 it comes in App42GCMService.java file, based on message event you have to parse it and save it on local database.

``javaMethod
App42Message appMessage = new FriendMessage(messageJson);
   String title = senderName;
   DBHelper.instance(this).insertFriendMessage(
                        (FriendMessage) appMessage);

``javaMethodEnd
