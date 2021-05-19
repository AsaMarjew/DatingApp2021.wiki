# Progressive enhancement

# Scope
To understand a scope first we need to understand a variable. A variable is a container with a name used for storing information or value. They store data in memory that can later be accessed, or a value can be reassigned. The scope in JavaScript refers to the current context of a variable and says something about the accessibility. 

* **Global variables** are variables declared outside a block.

* **Local variables** are variables declared inside a block.

A global variable is everywhere accessible except for in a block like a function, for, or if. A local variable is exactly the opposite: it only can be accessed inside a block like a function, for or if. If you want to use a local variable outside a block you need to pass it along. (Rascia, 2021)


# Context

# Hoisting
Hoisting refers to the reading behaviour of JavaScript. JavaScript interpreted code from start to end. 

```JavaScript
// The code that is written
console.log(x); // Use
var x = 100; // declared and initialized

// How JavaScript interpreted it
var x;
console.log(x);
x = 100;
```

In the example above it is visible how JavaScript views code. The variable x is not yet declared before it is used, JavaScript does not see a value in it, so the outcome is undefined (Rascia, 2021).This means that hoisting only happens when variables are declared and initialized after using. Hoisting only happens with var, if var is replaced with let or const the outcome will be a SyntaxError with a message so you can solve it quick. (Mozilla, 2021)


# Closure