# Readability
Readability is an overlooked thing if you are coding, but it is very important to take it seriously. It's very powerful if others can gasp your code in a second this means that they can start on their part of the project and not on trying to understand what is going on. There are many things that can help your code to be more readable.

### Placement
Placement refers to where the code is placed. For example, remember that all get functions are listed together at the top of the code. This way it is so much easy to search for parts and find them quickly.

### Indentation
Very important to not write all your code on the same line! This is horrible to read and change. Proper indentation or spacing helps with the readability of your code. 
``` javascript
if (condition) {
    if (condition) {
        // some code
    } else {
        // some code
    }
}
```

# Naming
Give your functions and variables proper names according to the purpose they have, to increase readability. When I'm coding I will always try to give functions a name of what they do, for example: 
``` javascript
function count(x, y) {
    return x + y;
};

function multiply(x, y) {
    return x * y;
};
```
(JavaScript Coding Standards | Coding Standards Handbook, z.d.)

## camelCase
Code is space sensitive, so in many cases, the spaces are removed. In the example below, you can see the first name is spelled like firstName. This way of writing is called camelCase. 

``` javascript
firstName = "John";
lastName = "Doe";
```
(JavaScript Style Guide, z.d.)

There are many ways to write words or small sentences so program languages can understand them, but I will be using camelCase throughout this project.

# Comments
Place useful comments where you can. Use comments like you would explain your code in person. Comments are the way to communicate with the reader. The reader needs to understand what you did and explaining through comments makes this way easier. 

``` javascript
// Single line comment

/* Multi
   line
   comment
*/
```

## When to use
* Above every section about a certain topic
* Above every function 
* Above a specific part of a function
* In the CSS covering a piece of styling, like the nav-bar

# Consistency
Be consistent with to choices you have made with your coding standards and define these standards in an early stage of your project. Nothing worst than changing naming afterward.

