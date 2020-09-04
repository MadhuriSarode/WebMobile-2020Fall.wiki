Student ID : 16294879

**Purpose** : Introduction and discussion on HTML and CSS.

**Plan** : Creating HTML page with various features, CSS task

**Programming elements** : HTML, CSS

**IDE used** : WebStorm

***
## _**HTML Introduction**_

HTML stands for Hypertext Markup Language. It allows the user to create and structure sections, paragraphs, headings, links, and blockquotes for web pages and applications. HTML was invented by Tim Berners-Lee, a physicist at the CERN research institute in Switzerland. Hypertext means a text that contains references (links) to other texts that viewers can access immediately.

## _**CSS Introduction**_

**What is it?** : CSS (Cascading Style Sheets) is used to style and lay out web pages — for example, to alter the font, color, size, and spacing of your content, split it into multiple columns, or add animations and other decorative features.

**Application** : We apply CSS to HTML documents.

**Structure** : An external stylesheet contains CSS in a separate file with a .css extension. This is the most common and useful method of bringing CSS to a document. You can link a single CSS file to multiple web pages, styling all of them with the same CSS stylesheet

**Working** : When a browser displays a document, it loads the HTML converting it into DOM, browser then fetches most of the resources that are linked to by the HTML document, such as embedded images and videos and linked CSS and parse them, creating display.

## Challenge 1 :  HTML Task

1. ### Created an HTML document index.html, in it we add many elements which a web page consists of commonly.
2. ### We create paragraphs and headings. 

The p tag in HTML defines a paragraph.HTML defines six levels of headings. A heading element implies all the font changes, paragraph breaks before and after, and any white space necessary to render the heading.

We see the heading Web programming in red color and paragraph lines all over the document.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%201.png)

3.  ### Unordered list : Here we see an unordered list with 4 items. The list is numbered in roman using style syntax.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%202.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%2011.png)
4. ** Ordered list **: here we see an ordered list with 4 items, the main difference between an ordered list and an unordered list is that with an ordered list, the order in which items are presented is important. Because the order matters, instead of using a dot as the default list item marker, an ordered list uses numbers.
We also added the ordered list link which takes you to a new page using span element.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%203.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%2012.png)

5. ### Div and span elements : Div is the division or section of HTML document, here we see various divisions which holds multiple elements in it. The HTML <span> element is a generic inline container for phrasing content, which does not inherently represent anything. It can be used to group elements for styling purposes.
_Here we see span element for color font style italics strong etc._

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%204.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%2013.png)
6. ### Inline and block elements

The following shows span which is an inline element its background has been colored to display both the beginning and end of the inline element's influence.
The following shows paragraph which is a block-level element its background has been colored to display both the beginning and end of the block-level element's influence.

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%205.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%2014.png)

7. ### Clickable image link
On the HTMl page we have a link which displays an image.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%2010.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%209.png)
8.### Video played using video tag

The <video> tag is used to embed video content in a document, such as a movie clip or other video streams. We see here a video embedded from w3 schools. we can also add many options such as auto play etc if needed.
An inline frame is used to embed another document within the current HTML document.
A Video element allows you to add media to your event page by pasting the HTML embed code or a YouTube or Vimeo URL link. An iframe element, short for inline frame, is an HTML element that allows an external webpage to be embedded in an HTML document.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%206.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%2015.png)
8.### Video played using iframe 
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%207.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%2016.png)
9.### Footer tag : A <footer> typically contains copyright and authorship information or navigational elements pertaining to the contents of the parent element. Here we see the mail address of the author in the footer.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge1/Documentation/File%208.png)


***
## Challenge 2 : CSS Task
1. The source code for google page is downloaded into IDE and web page is visualized.
The notification bar and image has been added at the top right corner of the page, this is by adding the image's address as href for the element and adding that each element in the division of the head which holds other elements. The order in which the elements added is important since it appears on the web page in the same order

![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge2/Documentation/File%201.png)
We see below that the 6 recently used sites addresses along with their logos have been listed, and also if the logo's links are clicked,
it will be opened in a new tab, so the** link are active too.**
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge2/Documentation/File%202.png)

We see the result below with notification bell icon , my profile picture and recently used sites.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge2/Documentation/File%203.png)

***
## Challenge 3 : Cube shaped colored grid

We create a container where we specify the grid sizes style and number. For each grid, using span element, we define the color. Because of the division of the container, each 3 grids stay in one row and we have 3 of those type.
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge3/Documentation/File%2017.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge3/Documentation/File%2018.png)
![](https://github.com/MadhuriSarode/WebMobile-2020Fall/blob/master/ICP2/Challenge3/Documentation/File%2019.png)

