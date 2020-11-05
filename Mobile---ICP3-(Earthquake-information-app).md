**Student ID : 16294879. Name: Madhuri Sarode**

**Purpose** : Learn how to use RESTful Services, ListView,Adapter,Recycling, Multi-Threading and Async Task

**Plan** : Developing earthquake information application for Android

**Programming elements** : Basics of Android (Activity)

***
# Task : Earthquake information application
Here a simple application, which will list the earthquakes that has occurred at the current date and time(the most recent) and shows it's magnitude. Once clicked on it, it redirects us to the USGS page which shows more details along with interactive maps.

### Source code functionality:
The below activity shows the first page or the starting point of the application where it hits the USGS URL and calculates the required results.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC11.png)
### TODO 1,2,3
In this class,a connection has been established with the USGS website and response is recorded and stored as JSON format.
From the JSON file, the required results/attributes are extracted and used for showing the results in the application.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC12.png)
### TODO 4
Below code the new intent created to follow the URI of an earthquake selected by the user.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC13.png)
### TODO 5
Internet permissions are added so that the application can make network calls.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC14.png)

JSON response from USGS
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC10.png)

### Extra ArrayAdapter and ListView used to show the location list (New screen)
Here a new array adapter is created holding the location list details. And the array adapter is assigned to listview object of the screen
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC15.png)

***


### Application UI

Below is the main first page which shows few statistics to the user.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC2.png)
### Button - List of Locations of the quake
Shows only the list of locations of the quake. And the list inturn shows the JSON response of details URL of the quake which is a property in the USGS response page.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC4.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC5.png)
### Button - Number of quakes reported
This shows the number of currently showing quakes
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC6.png)
### Button - Highest Magnitude of earth quake
Shows the highest magnitude of the quake from the list.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC7.png)
### Button - View the quakes with details
This shows the details such as time date and link to USGS website of the earth quake.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC8.png)
The interactive map and details of the selected choice.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP10/Documentation/Mobile_ICP3_SC9.png)
