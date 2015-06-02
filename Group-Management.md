In WhatsApp application Group Chat is a more interesting feature. where you can send message in a group and received to all users that are subscribing to that group.We have also implemented same feature in our case study application where you can :

* Create Groups with name and icon.
* Group Owner can add(Subscribe) more and more friends to join that group.
* Editing GroupInfo and group exit.

### Group Creation 

First When a person select new Group option from menu. it goes to GroupCreationActivity.java class.Where he can enter the name and image for group and have to click on next button on Top where here can go for FriendSelectionActivity.java file to add more friends in Group.

``javaMethod

private void createGroup(final String channelName,final String groupName){
		new PushNotificationService().createChannelForApp(channelName, "Hello", new App42CallBack() {
			
			@Override
			public void onSuccess(Object arg0) {
				// TODO Auto-generated method stub
				onGroupCreated(channelName,groupName);
			}
			
			@Override
			public void onException(Exception arg0) {
				// TODO Auto-generated method stub
				onError(arg0.getMessage());
			}
		});
	}

``javaMethodEnd

**Adding Friends in Group **: Once group has been created you have to subscribe friends in that group for groupChat.

``javaMethod

 PushChannel.subcribeDevicesToGroup(selectedFriendList, App42ChatApplication.getUserId(), groupId);

``javaMethodEnd

### Editing GroupInfo and group exit 
You can also edit group by switching to group from ChatScreen and see all information related to this like :
* Users that are subscribed to that group.
* Owner of group 
* Group name and icon and able to edit them.
* Option to exit from group.

**Fetching list of all subscribed users :**

``javaMethod
new PushNotificationService().subscribeToChannel(group.getGroupId(),
                userId, new App42CallBack() {
                    @Override
                    public void onSuccess(Object arg0) {
                    }
                    @Override
                    public void onException(Exception arg0) {
                    }
                });

``javaMethodEnd

**Editing GroupName** 

``javaMethod
GroupMessage groupMessage = new GroupMessage(group.getGroupId(),
                group.getGroupName(), App42ChatApplication.getUserId(),
                groupName, MessageType.GroupNameChange,
                App42ChatApplication.getUserId());
        DBHelper.instance(this).insertGroupMessage(groupMessage);
        try {
            PushChannel.sendMessageToGroup(groupMessage.getMessageJson()
                    .toString(), group.getGroupId());
        } catch (JSONException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }

``javaMethodEnd

*Editing GroupIcon** 

``javaMethod
GroupMessage groupMessage = new GroupMessage(
                        group.getGroupId(), group.getGroupName(),
                        App42ChatApplication.getUserId(), imageUrl,
                        MessageType.GroupIconChange,
                        App42ChatApplication.getUserId());
                DBHelper.instance(GroupInfoActivity.this).insertGroupMessage(
                        groupMessage);
                App42MessangerService.sendImageMessageToGroup(
                        group.getGroupId(), imageUrl, groupMessage);
``javaMethodEnd

**Exit or UnSubscribe from Group ** 
``javaMethod
App42MessangerService.exitFromGroup(App42ChatApplication.getUserId(), group.getGroupId(), this);
``javaMethodEnd