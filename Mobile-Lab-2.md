**CSEE 5590-0002/COMP-SCI 490-0002: Web/Mobile Programming**

**Web Lab - Source Code – Lab1**

**Team ID – 3**

**Team Members**
Roshna Toke (23)
Manaswini Vedula (24)
Yamini Saraswathi Bommineni(3)

**Login Android application**

Introduction

Developing a basic Android Login application for displaying user details using
Android Studio and SQLite Database.

Features

1. The Website allows Users to register through the SignUp page and once the users register, they can go back to the Login page. They can log in with their credentials and can view the details.

2. The User also redirects to the Facebook Page by clicking Social Login Button.

Approaches

Creating a Database and a table named “user” and inserting values into it.


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/ls1.PNG)


These Users define methods to check if email already registered, whether the given credentials match and the last method to fetch data related to the “primary key.”

![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/ls2.PNG)


In the Main Login Page Checking the credentials to log in


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/ls3.PNG)


In the Signup page, it checks whether all fields are filled or not. Secondly, it checks the passwords match or not, and finally, it checks whether the email already exists or not.


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/ls4.PNG)


The View page displays the user details with the help of the String builder.


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/ls5.PNG)


Workflow:


Initial Login Page

![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/l1.PNG)


After clicking on Sign In we need to enter all the details else it will display a message saying Fields are empty.

![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/l2.png)


When both passwords do not match it will display a message saying that passwords do not match.

![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/l3.png)


When the email already pre-exists it will display a message saying that email
already exists.

![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/l4.png)


When we enter all details correctly then it will say Register Successfully.


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/l5.png)


When we enter the wrong credentials for login then it will pop up a message saying wrong credentials.


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/l6.PNG)


After Successful Login, it will display the user details.


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/l7.PNG)


When the user clicks on the Social Login button it redirects to the Facebook home page.

![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/l8.PNG)


Conclusion:


By doing this task we got familiarity with the Android Studio modules, switching
between activities and SQLite Database CRUD operations

TASK 2 – ANDROID CHAT APPLICATION

Introduction

This Application is a Real-time Android Chat Application that uses Firebase as its storage. Very few applications work on peer to peer basis. Peer to Peer basis application creates a connection between your device and each of your contact’s devices. Other applications use servers to connect to the devices. WhatsApp uses the server’s connection to send texts and media.

Objectives

To build a user-friendly application with calling, texting, sharing media features, and to make it compatible with all android versions.

Approaches

We were inspired by Chat application’s features which were developed from simple text messaging to audio calls, media and Location sharing, Video calling.

Parameters

Android studio
Firebase
SQLite

Workflow

1. When the Application opens, it asks for Email and Password as shown below in the second picture. If you are a new user click Sign up and get registered by filling the Signup form. Then you can Log in with your credentials. If you are already a registered user you can directly enter your credentials and Log in. Receive messages and Contact requests are displayed on the notification bar.

![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/1.png)



![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/2.png)


2. The Main page appears like the below image which contains Chat windows and Contact List. The menu bar on the top right has options to check our Profile, Contacts, Notifications and to Log out. 


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/3.png)




![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/4.png)




![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/5.png)



At the very first login, we fetch data from firebase and store it in local DB using SQLite.





![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/6.png)



3. Users can see his/her past conversations in the Chat windows and can make an audio call, share images, Videos, and Emojis. Last seen and all message timestamps are displayed. Users can send voice notes using the microphone. We can delete the conversation and can Update the contact details of our friends. Delete Contact option will unfriend the contact.

![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/7.png)


4. To add friends who are not in our contact list we can add them through Add Contact options where he must enter his friend’s registered email address. This sends a request to your friend. Request can be Accepted or Rejected. Only after he accepts your request you will be able to chat with him. To see the newly added contact in your contact list, refresh the list and search for the contact.



![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/8.png)


5. Notifications will be displayed as shown in the below image.


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/9.png)


6. User has an option to Log out. If he clicks Log out, a warning message pops up asking you whether you are sure to log out. You will stop receiving notifications if you Log out.


![](https://github.com/manaswinivedula/Mobile_programming/blob/master/Lab2/Documentation/10.png)


Conclusion:


This application is developed for all android versions. It doesn’t work on IOS and Windows. It
requires less storage and keeps the user’s details secured making it a user-friendly application.


References

https://www.androidtutorialpoint.com/firebase/real-time-android-chat-application-using-firebasetutorial/
https://www.youtube.com/watch?v=gPqJcPtN18I&list=PLxefhmF0pcPmtdoud8f64EpgapkclCllj