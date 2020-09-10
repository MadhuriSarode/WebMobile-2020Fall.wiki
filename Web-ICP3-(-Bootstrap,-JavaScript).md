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

**We have a switch case here which decides the result of the game. It check according to the rules of the game the pair of inputs from computer and user and outputs the result to its section triggering the function for score keeping and  animation for win lose or draw of user. **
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







