# Data Structures: Objects and Arrays
**Data sets**
The world is full of data that can be noted, but what do we do with all this data? To work with a lot of digital data, a way must first be found to structure and present this in the right way.

**Properties**
A series of numbers is stored as text, the property of this object is now text. But with this series it is now difficult to calculate, we would first like to split the figures and define (adjust the property) to actual figures. Every JavaScript value (value) has a property, except for the values ​​null and undefined.
Value.x gets the property of the name “x”.
Value [x] evaluates the expression x from a string and converts it to a string.

**Methods**
Properties with functions are called methods. Methods can perform certain functions to perform certain actions, often only the commands are visible and a lot happens behind the scenes.

**Objects**
Just like arrays, objects have multiple variables, only now do they have a property and a property value.
var car = {type: "Tesla", model: "S", color: "gray"};
In this example, type is the property and Tesla is the property value. The value is bound to the property and can thus be called up, replaced, or added.

**Statistics**
Correlation is the measure of dependence between statistical variables (measure). JavaScript has built-in functions that can perform statistical calculations, including a large set of data.

**Loops**
A loop is very useful when a task has to be repeated more often. For example, you can write code that automatically checks whether a variable is present in a sequence.
for (i = 0; i <5; i ++) {
  text + = "The number is" + i + "<br>";
}

(Haverbeke, 2018a)

# JavaScript and the Browser
The **Hypertext Transfer Protocol (HTTP)** is a protocol for retrieving data between networks. HTTP treats the network as a flow in which pieces of data end up, these must be transported in the correct order and ultimately reach the correct destination. Translating this into the correct way is very difficult in practice.

**Transmission Control Protocol (TCP)** is a protocol that helps with this, it is a communication language that any device connected to the internet speaks. Computers can communicate with each other by listening and talking, they must connect to the same port. The listening computer is called the server and the connected computer is called the client.

The **World Wide Web** is a set of protocols that allow us to access web pages in the browser. Devices connected to the Web are assigned an IP address, a number that is required when sending messages to the machine.

**Hypertext Markup Language (HTML)** is a document format for web pages, this format consists of tags (between <and>) with text. In addition to the standard HTML attributes, attributes can also be written with <script> that adds bits of JavaScript to the document. In this way, a web page becomes dynamic, and many more functionalities are possible.

(Haverbeke, 2018e)

# The Document Object Model
The browser's structure to display a document is called the document object model (DOM). It indicates how a web page is structured: HTML - head / body - title / h1 / p and so on. You can see it as a tree structure: trunk, branches, peeling (node). This way you can also navigate the DOM more easily by using firstChild, parentNode, Siblings, and so on, these elements can also be manipulated using JavaScript.

By using parent, child and siblings you can easily make certain changes related to elements. But there is also a more specific way, namely assigning IDs. By giving an ID to HTML elements you can look them up specifically via JavaScript with getElementById. The strength of this is that a single element is adjusted and the weakness is also discussed because you do not have a dynamic page.

A certain styling is given from the DOM, for example, it is not necessary to indicate that a link has a blue color. These are standard formatting principles that are always implemented. In addition, Cascading Style Sheets can provide new rules for the design of an HTML page.

(Haverbeke, 2018f)

# Handling events
Event handlers are used to respond to events, they listen behind the scenes to which event is happening at that moment. Many JavaScript events are related to forms, where they use the input as a “button”. When a value is entered, nothing seems to happen. This is because there is no "built-in" behavior however, something does happen: a click event takes place (Feenstra, 2014). The click on the button will set this of not when the rest of the page is pressed. For a node with an onclick attribute, it’s the same.

We also can see which mouse button was pressed for that, we need to look at the event object’s button property. If a button is pressed inside a paragraph all elements inside this paragraph will also see that that button was pressed. But the most specified handler (the one on the button) gets to go first. This is also called propagate, it works just like the DOM relations. First, the node where the event happens, then the parent node, and the document's root. With a target property, it is possible to also listen to a button on an outer node.

There are many default actions build in the browser, if you want to change this normal behavior you can use a 'preventDefault'.

Currently, there are two types of ways to point at things on a screen: the use of a mouse and touchscreen. When you click the mouse button the events “mousedown” and “mouseup” come into play. Also, you can track the position of the mouse, for a hover or drag effect. 

For the touch events you can track the “mousedown” and “mouseup” events, but you cannot track the position of the “mouse” or finger in this matter.

There are many more events like scroll, focus, load, timers, etc. 

(Haverbeke, 2018b)

# HTTP and forms
The HTTP short for Hypertext Transfer Protocol is the mechanism through which data is requested and provided on the World Wide Web. When we enter a URL in the address bar the browser makes a request, when this result is an HTML page it refers to other different files. The browser makes multiple GET requests to get all those resources at the same time. 
**GET**: get the specified resource.
**POST**: send information to it. 
Let’s look at an URL as a query string of a form that has been sending to the server.
GET /example/message.html?name=Jean&message=Yes%3F HTTP/1.1

**?**: this question mark indicates the end of the path part of the URL.
**name=Jean** and **message=Yes**: these are the tags from the form and the values that has been entered. 
**&**: the and sign is used to separate the pairs.
**%3F**: is a question mark that belongs to Yes, but because it is in a query language it is the code for the question mark otherwise it will mean something different.
**HTTP**: is the request made to submit the form.

Fetch is an interface through which browser JavaScript can make HTTP requests. Calling this returns a response object with information about the server’s response. These requests can rest a lot of sensitive information that needs protection, like a password. Wrapping URLs in HTTPS makes it harder to read and tamper with. 
When you entered a form and then the page for some reason reloads all your entered data is lost. localStorage and sessionStorage is a solution for this problem. localStorage stores your data locally forever until you clear it. sessionStorage safes it until the browser is fully closed.

(Haverbeke, 2018d)

# Higher order functions
Abstractions give us the ability to see problems at a more abstract (higher) level because they leave out details. A function in a function in JavaScript is an example of an abstract level element and therefore they are called a higher-order function. The values in a function only exist in that function, so if there is a function in a function, the value can only be passed forward not backward. But a function can return a function as output. 
A higher-order function is often used with a great data set. To store data efficiently you can use an array, which is very easy to read.

```javascript
{
  name: "Coptic",
  ranges: [[994, 1008], [11392, 11508], [11513, 11520]],
  direction: "ltr",
  year: -200,
  living: false,
  link: "https://en.wikipedia.org/wiki/Coptic_alphabet"
}
```

With an array, you can perform a number of higher-order methods. After you loop through them with forEach you can use a variety of different methods like filer to return a new array containing only elements that met the set conditions.

(Haverbeke, 2018c)
