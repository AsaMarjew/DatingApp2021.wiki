# General
Linters and formatters make the lives of a programmer easier. They are programs that check the code you've been writing, they can detect errors and styling flaws. Linters analyze your code for potential errors, unused variables, etc. You can have this automatically fixed or give a warning. Formatters do not fix errors but ensure that the styling of your code is good and consistent. This way you can quickly type code without paying attention to spaces and semicolons because they are automatically cleaned after you.

# Linters
There are different kinds of Linters, who can detect different problems with your code. JSLint uses a pre-set rules who can detect the structural problems in your code. JSLint mainly looks at the syntax of your code. It is more limited than ESLint because you don't have a config file to write your own rules. ESLint works with a config file where you insert rules that you runs to see if your code complies. ESLint is useful because there are many plugins available to extend the linter. (OpenJS Foundation, z.d.)

### Example
``` javascript
function sayHello(name){
    alert("Hello " + name);
}

name = "Douglas Crockford";
sayHello(name)
```

1) Expected one space between ')' and '{'.

`function sayHello(name){`

2) Expected 'use strict' before 'alert'.

`alert("Hello " + name);`

3) Undeclared 'name'.

`name = "Douglas Crockford";`

4) Undeclared 'name'.

`sayHello(name)`

5) Expected ';' and instead saw '(end)'.

`sayHello(name)`

(Zeunert, 2015)

# Formatters
Formatters keep your code clean just like linters, they are implemented in your code editor. For example, for this project, I used Prettier to check and automatically change my code. There are many more formatters to help you do that so you can focus on actually writing code.