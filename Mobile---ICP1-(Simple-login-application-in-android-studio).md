**Student ID : 16294879. Name: Madhuri Sarode**

**Purpose** : Learn how to create, build, run, and debug a program in Android Studio.

**Plan** : Installation of Android studio, Hello World program for Android OS

**Programming elements** : Basics of Android (Activity)

***
# Task : Simple Login: Create a basic login application
Here a simple login application is created, where once the user is logged in, they will be able to see a fall tree along with their name and logged in current date and time.

### Source code functionality:
**Main activity**
Below we see the login function called on click of login button, it does the following

* Extracts the username and password the user inputs and checks if they match the values of present user details recorded in the code.
* If the user tries to login with wrong details(or not having an account) after 3 attempts the login button is disabled.
* If the user provides right details, the login button is redirected to the welcome activity page where current date time is printed along with the logged in user's name. 
* A sign up function is triggered if user clicks sign up button directing him to signup page.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC1.png)

***

**Welcome activity page**
Here the logged in user is directed to, the user's name input is extracted from it's text field and displayed.
The Logout button returns to the home page login screen.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC2.png)

***

**Signup page**
In this function, the user details are collected and with sign up button click, user is logged in. The user's name is carried to welcome activity page to display there(dynamic) along with the logged in date time.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC3.png)

***

### Results shown in Application
**Application Icon**
We can see the application icon which has a Fall color tree image
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP_SC15.png)

***

**Login Page**
In the login page, if correct username and password is given, it is redirected to application's next activity.
We see the user's name, toast message and current date time of the login.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC8.png)
If wrong set of user details are given, a message `no such user` is displayed.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC6.png)

***

**Logout function**
If logout button is clicked, the user is logged out and directed to home login screen.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC11.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC13.png)

***

**Sign Up screen**
The sign up button takes the user them to the new screen to provide details, and this in turn is redirected to welcome activity page where already present users are taken to. 
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC4.png)
We see the screen displaying the new user's name dynamically.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC7.png)

***

**Wrong Login attempts**
If the user provides wrong account details and tries to login for 3 consecutive times, the login button is disabled.
The number of attempts available is decremented at each try, as shown below. 
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC12.png)

***

**Mail message icon**
Once the mail floating icon is clicked, it displays a message showing the mail address.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP8/Documentation/Mob_ICP8_SC9.png)
