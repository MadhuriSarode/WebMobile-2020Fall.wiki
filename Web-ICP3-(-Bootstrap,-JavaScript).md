##  Name : Madhuri Sarode

##  Student ID : 16294879

# Bootstrap, JavaScript

***

**Purpose** : Learn about Bootstrap, responsive grid programming and JavaScrip, its various features such as Flexbox, grid layout,Container's types and functions, Responsive design with column wrapping, nesting, breakpoints, etc.

**Plan** : 
* To build the game of rock paper scissors using JavaScript.
* Create a webpage like the mockpage given

**Programming elements** :Bootstrap, JavaScript

***

# What is Bootstrap grid?
1.  Originally developed by **Twitter**, Bootstrap is a front-end web framework that’s revolutionized modern web development.Like any grid system
2.  The Bootstrap grid is a **library of HTML/CSS** components that allow you to structure a website and place a website’s content in desired locations easily. 
3.  Bootstrap is a **mobile-first framework**, by default whatever is designed or created will be mobile compatible or responsive.Bootstrap understands **HTML5 elements**.

# Why Bootstrap Grid?

1. When using a system or framework – as Bootstrap – we expect from it **basic responsive layout foundations**. Those should help save the time devoted to building up those foundations by ourselves.
2. Bootstrap uses CSS, however it's different to writing your own. The **CSS are all pre done** so you just add a class to a HTML element and then it will use that CSS.
3. Bootstrap allows you to **easily create a responsive**, **cross browser compatible website really easily**. For example making the site responsive **without Bootstrap would require you using many Media Queries etc**, whereas with Bootstrap you can just give your divs class names to make it responsive.

**Current Bootstrap Version**
Bootstrap 5 Alpha was officially released on 16 Jun 2020.
A few major changes have been made such as removal of jquery from Bootstrap 4 version.


# JavaScript

* Most well-known as the scripting language for Web pages.
* JavaScript is a prototype-based, multi-paradigm, single-threaded, dynamic language, supporting object-oriented, imperative, and declarative (e.g. functional programming) styles.
* **Features like:**
         1. animated graphics
         2. photo slideshows
         3. autocomplete text suggestions
         5. interactive forms
* **Used for**
         1. Adding interactivity to websites
         2. Developing mobile applications
         3. Creating web browser based games
         4. Back end web development


***
# ICP Challenge 1 : Rock Paper Scissors

`The source code for the following task is available [SourceCode](https://github.com/MadhuriSarode/WebMobile-2020Fall/tree/master/ICP3/Rock_Paper_Scissors) `

**Below image shows the html code for the web page of the game. The stylesheet index.css has been applied and referenced in the html document.**
**We see that many pictures(png and jpeg) have been used with various animation styles. The scipt rps.js has been loaded at the end of the html.**
### Functionality : 
**There are 3 choices offered to user, as the user clicks a button, an event listener from the script is called.**
**The score board display holds the score for both the user and the computer.**
**There is a result division which holds a message at start and then updates it according to the game results between computer and user.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS1.png)

**We see below the javascript main function which calculates the game results.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS2.png)

**We see below the random choice generator between the 3 choices which is the player computer in the game.**
**We see that a Math.random function generates a random number between 0 and 1 and when it is multiplied by 3. The math.floor function round a number downward to its nearest integer. Hence we get the output 0 or 1 or 2 using which we pick rock or paper or scissors from array of choices.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS7.png)

**We have a switch case here which decides the result of the game. It check according to the rules of the game the pair of inputs from computer and user and outputs the result to its section triggering the function for score keeping and  animation for win lose or draw of user.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS8.png)


### Styling
**We see few of the CSS styles applied to the web page. Flexbox container is used for scoreboard for adding the user's and computer's score side by side and also for responsiveness.**

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS9.png)

**We see the animation the title rock-paper-scissor of the UI page perform as CSS below.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS10.png)

**Below is the final UI page for the game. It is responsive too when screen size changes.We can see the scoreboard, logo, welcome message, buttons for rock , paper and scissors choices from user. The score board has the logos for user and computer for better perception of the UI.**

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS3.png)
### Game won by user:
**We see below that the user wins the first game and his score is incremented. There is also a smiley face showing the win.**
**Also the winning side's choice and name appears first making it clear it beats the other.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS4.png)
### Game is draw:
**We see that in the below game there is a tie between the user and computer. Hence no score changes are made.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS5.png)
### Game lost by the user:
**We see in the below image that the user loses to the computer which gains a point.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/Rock_Paper_Scissors/Documentation/Screenshots/ICP3_RPS6.png)



***

# ICP Challenge 2 : RWD Task

**We create a responsive web page which should be working and adjusts itself on various screen sizes.**

**The source code for the below task is here, [ResponsiveWebDesign](https://github.com/MadhuriSarode/WebMobile-2020Fall/tree/master/ICP3/RWD/Source/RWD%20Task)**

**`Row 1 : image + title`**

**The following image shows the usage of container-fluid class. We see that, the first div uses only 2 columns out of 12( as available to the bootstrap row) and in that an image of specific size is displayed.**
**The next 10 columns( filled in by auto-layout filling), two headings, name and description is printed below each other.**
**We see that both the image and title are on the same row next to each other, which is a bootstrap functionality. Also, the font family lato has been used for the text.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD1.png)
**`Row2 : "for reference only" & 2 boxes + one image`**

**In the below image we have html for displaying for reference only and 2 boxes on left hand side. We use this second row's first 2 columns to display the text "for reference only", 2 boxes and their color codes. Since the columns are only 2, the text is wrapped adjusted and visible vertically.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD2.png)
**The next 10 columns is for the big image that is displayed.**

**The following is the code which displays color and style for the 2 boxes.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD11.png)

**`Row3 : 3 images`**

**We see that for the third row, we are displaying 3 images and hence dividing the 12 columns into 4,4 and 4 for each. Thumbnail class is used for styling and each image carries a caption which is active and opens a link when clicked in a new window.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD3.png)

**The final UI for the task is as follows. Same as the mock page.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD4.png)

_`Screensize changed to check responsiveness`_

**Responsiveness is shown in the row 2 where the boxes, their hexadecimal values and the text "for reference only" line up below each other.**
**Also the 3 images in row3 line up below each other.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD5.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD6.png)

**Screensize decreased further will make the image in row2 to line up below colored boxes. This shows the power of bootstrap.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD7.png)
**The active link which opens when APPIFY, the caption of first image is clicked.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD8.png)
**The active link which opens when Sunflower, the caption of second image is clicked.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD9.png)
**The active link which opens when BOKEH, the caption of third image is clicked.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP3/RWD/Documentation/Screenshots/ICP3_RWD10.png)








