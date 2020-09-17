##  Name : Madhuri Sarode

##  Student ID : 16294879

##  JavaScript, jQuery

***

**Purpose** : Learn about object-oriented JavaScript along with jQuery. We also learn how to access APIs using jQuery.

**Plan** : 
* To build a web page which shows the hovered image in the target location.
* Create a webpage which finds the github user who's name is input and show their details.

**Programming elements** : JavaScript (OO), jQuery


***


# Task1 : Hover Image

***
The source code for the task is [HoverImage](https://github.com/MadhuriSarode/WebMobile-2020Fall/tree/master/ICP4/Task1_HoverImage/Source/Hover)

The Html code for the functionality is shown below. The javascript file used is linked(hover.js).
Three different image's URL in their respective `div` and an empty image `div` which holds the hovered image is shown.
The functionality here is that, every-time an image is hovered, a function upDate(this) function is called.
And every-time the mouse pointer is hovered out of that image, unDo() function is called.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task1_HoverImage/Documentation/Screenshots/ICP4_SC1.png)

In the following JavaScript, we see that the function upDate(this) sets the image's source URL to the target location for viewing.
unDo() function removes the image URL set and clears the screen once mouse if hovered out.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task1_HoverImage/Documentation/Screenshots/ICP4_SC2.png)

No image is set in the image screen except for the welcome message.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task1_HoverImage/Documentation/Screenshots/ICP4_SC3.png)

Once the mouse pointer is hovered, the same image is set in the screen along with the respective message.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task1_HoverImage/Documentation/Screenshots/ICP4_SC4.png)

***

# Task2 : GitHub User Finder

***
The source code for the github user finder project is [GitHubUserFinder](https://github.com/MadhuriSarode/WebMobile-2020Fall/tree/master/ICP4/Task2_GitHubUserFinder/Source)

The HTML page which takes the user name as input and displays that user's details.
The jquery.js library is used which is linked to the HTML page along with the script.js.
Below container holds the fields for the user's details and image.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task2_GitHubUserFinder/Documentation/Screenshots/ICP4_SC5.png)

The script.js javascript file has document.ready which triggers getGitHubInfo function when a username is input.
If the response from gitHub site is 200, the user was found and their details is displayed, else no profile message is shown.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task2_GitHubUserFinder/Documentation/Screenshots/ICP4_SC7.png)

The XMLHttpRequest is made and using a **callback** function resulting response from the github site is returned to main (document.ready) calling function where it is stored in response variable.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task2_GitHubUserFinder/Documentation/Screenshots/ICP4_SC6.png)

We see the main screen of the webpage below. The input MadhuriSarode id given.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task2_GitHubUserFinder/Documentation/Screenshots/ICP4_SC8.png)
The details of the user is displayed along with the image. An active Github link is also shown.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task2_GitHubUserFinder/Documentation/Screenshots/ICP4_SC9.png)
When the active link is clicked, the user's github page is opened in new tab.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task2_GitHubUserFinder/Documentation/Screenshots/ICP4_SC10.png)

When a name is input for which no user is available, the no such profile message is displayed.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP4/Task2_GitHubUserFinder/Documentation/Screenshots/ICP4_SC11.png)



