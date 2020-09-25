##  Name : Madhuri Sarode

##  Student ID : 16294879

##  Angular

***

**Purpose** : To discuss the importance of Angular and elements of Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)

**Plan** : 
* To build a web page which shows the To-do application
* Develop a basic countdown timer application using Angular elements. It continuously decrements display of the months, days, hours, minutes, and seconds to a user-entered event.

**Programming elements** : Angular, HTML


***


# Task1 : ToDo List

The below HTMl code shows the layout and page setup of the ToDo List web application.We see that there are 2 tables, the one where new and in progress tasks are added and the other where completed tasks are added. Various buttons to add remove and complete tasks are also shown
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC3.png)

The functions to handle the operations the user does with each task is in the typescript file below. Each new task is added into the list, finished task is pushed to completed list and tasks can be deleted from both the tables at any time.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC2.png)


Below we see the web application , initial stage
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC5.png)
4 tasks are added with specified priority, they are in in-progress table
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC6.png)
If the tasks are marked done, they are moved to completed table
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC7.png)
The tasks can be deleted from both tables.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC8.png)

# Task2 : CountDown timer
The below file shows the typescript file where the functions for countdown timer is written. The countdown timer's logic is that it subtracts the specified date and time from present time and displays the remaining time in terms of days hours minutes and seconds.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC1.png)
The HTML layout where the timer is displayed is also shown.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC4.png)
The timer counts down from September 26th 2020 12:00:00 time which is set. As we can see, for the whole time the timer keeps counting down.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP5/Documentation/Screenshots/ICP5_SC5.png)