Web API for sending and receiving offline messages.   
  
### Authentication Module:   
1- User can register and login to the system.  
2- User is given a token for login.   
3- For security concerns, the given token are expired after 24 hours of being generated.  
  
### Messaging Module:   
1- User can send a message to any other user in the system by using their username.   
2- In case, the user was not found, a warning will be shown and the message is not sent.   
3- When the message is sent, timestamp field is set.   
4- When recipient retrieves messages, all received messages' received date Field will be set.    
5- Only first 10 characters are shown for each message.  
6- When the recipient opens a message, read date will be set.  
 ![](https://github.com/sarahbe/OfflineMessages/blob/master/setDate.png)  
7- When a user sends a message, the system first checks if this user is blocked by the recipient. 
If he is blocked, the message will not be sent, and _**no**_ warning will be given

### Exception Handling  
All exceptions are caught and redirected to a general handler, after that only a provided message will be shown to the user.   

### Architecture and used libraries:  
1- the system is built according to testable and secure layer architecture.   
2- dependency injection was done using Unity library.   
3- Model Factory pattern was used in order to reshape the response object returned to the client.   
4- API help page configuration was done to help show the available services.   
![](https://github.com/sarahbe/OfflineMessages/blob/master/helppage.PNG   )  
5- Authentication was done using Owin and identity. 