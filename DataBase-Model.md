In **Database Model**, we are describing how we are storing messages and contacts in application database.

Here are the table structure we are using in our Data Base.

*** Users table :** Table save data related to all users .Whenever user refreshes the contacts or in case of auto refresh this table is updated based on phone contacts. Its properties are :
                              
                                --> userId : Contact number of friend

                               --> displayName : friend name 

                                --> status :  Friend Status

                               --> lastMessage : last message sent by friend

                                --> picUri : Friend profile pic Uri

                                --> dateTime : last communication time

 *** Groups table :** Table save data related to groups.Whenever user subscribed to new group this table is up[dated. Its properties are :

                               > groupId: GroupId of group

                               > displayName : Group name 

                             > Owner:  Owner of group that has created the group and has                 a                                  right to add more users in the same group.

                               > lastMessage : last message sent by friend

                               > picUri : Friend profile pic Uri

                               > dateTime : last communication time

                               > Sender : last message senderId 

Once these table are created to load total friends and groups in the application.Now its time to save all messages related to a specific group and a friend when we are continue messaging them.So to store all message related to user we have created tables.Whenever user want to message to a friend or in a group all the previous message are retrieved from these tables explained below.

  * "user_" + userId Table : Table store all the message related to friend chat.
              Its properties are
             > userId:  senderId can be you and your friend
             > message : message is sent may be text or image
             > messageType : Text or Image
             > dateTime : sending time of message

* "group_" + groupId Table: Table store all the message related to a specific group.
                                                   Table properties are :
              > sender:  senderId who sent the message
             > message : message is sent may be text or image
             > messageType : Text or Image
             > dateTime : sending time of message

### DBHelper : 

Here we have created a singleton class named as DBHelper that will do all necessary stuff related to database like.
*  Creates Database and maintain their versions 
* All CRUD operation also performed by this java class.
* It performs all the queries from QueryGenerator  based on request.

### QueryGenerator : 
This java class maintain all the CRUD queries that should be performed on the database.
* Insert/Update User.
* Insert/Update messages.
* Create table for specific user to store its messages.
* Create table for specific group to store its messages.

