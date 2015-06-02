Let’s look at the object model we are using in our application.

1. IUser : An interface for basic user information like userId,name, picUri, status.
1. IGroup : Similarly an interface basic groupInfo like groupName,groupId,groupIcon
1. App42User : It’s a wrapper for users and implements IUser interface.
                                     Properties : 
                         userId, name, picUri, status, lastMessage, lastCommTime
1. Group : It’s a wrapper for group implements IGroup
                         Properties : 
                         groupId, groupName, picUri, lastSender, lastMessage, lastCommTime

1. App42Message : Parent class that handle all the push messages.
                   Properties : 
                         senderId, message, eventType, messageType, sendingTime

1. FriendMessage : Inherited from App42Message for friend messages.
1. GroupMessage :  Inherited from App42Message for group messages.
                                   Properties : groupId,groupName,senderName
