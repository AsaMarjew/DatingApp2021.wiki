# JavaScript Templating
Templating keeps the logic of an application separate from the presentation, this will also keep your HTML and JS files clean. This means that the data shown on a website is implemented with the JavaScript templating language. In other words, data is translated with JavaScript from the database into HTML and shown on a browser. There are many templating libraries, I've looked at the 5 most popular ones and compared them.

![Templating](https://github.com/AsaMarjew/DatingApp2021/blob/main/static/media/Templating.png)

**Mustache**

Mustache is a web template system available for many different languages. It is described as a "logic-less" system because it lacks explicit control flow statements (if, else and for loops), instead tags are replaced with a value(s). The name refers to the braces used { }.

    Mustache.render("Hello, {{name}}", { name: "Jack" });
    // returns: Hello, Jack

Pros:
- Simple templating
- Open-source
- Small

**Handlebars JS**

Handlebars.js is an extension of the Mustache templating language. Same as Mustache, Handlebars is a logicless templating language that keeps the view and the code separated. 

You can see Mustache and Handlebars as the same templating language. The syntax is the same.

**Embedded JS Templates**

Embedded JS also known as EJS lets you generate HTML-markup with plain JavaScript. It's an easy-to-understand concept because it just likes using JavaScript, no need to waste time on figuring out how to use the new syntax. EJS is straightforward, it uses tags.

    <head>
        <%- include('../partials/head'); %>
    </head>

Pros:
- Very easy to understand
- Just plain JavaScript
- Quick to learn
- Open-source
- Large and understandable documentation

**TypeScript**

For application-scale JavaScript development, you can use TypeScript. It's a typed superset of JavaScript that compiles to plain JavaScript.

Pros:
- Typesafe
- JavaScript superset
- Open-source

**Pug**

Pug was formerly known as "Jade", they had to change their name due to copyright issues. Pug is a high-performance template engine implemented with JavaScript for Node.js and browsers. As a web designer or developer, you have to write a lot of HTML code, this is not a difficult task but very much time-consuming. Pug compiles HTML and has a simplified syntax, who makes it easy to write reusable HTML code and render data pulled from a database.

Tag:
```
div.remark
    p Pug rocks!!
```

HTML outcome:
```
<div class="remark">
    <p>Pug rocks!!</p>
</div>
```

Pros:
- Elegant HTML
- Open source
- Very short syntax
- Reusable HTML

Cons:
- Learn a new syntax

## Conclusion

For this project, I will be using Embedded JS as a templating language. This is because implementing this language will look the same as JavaScript, which is in this state of the project a good start. I feel like this is more like a beginner's level of templating. 

Pug is very intriguing as well because it will make writing a lot of HTML very much easier. But it will take a while to get used to the new syntax. Which makes it for this project not the most suitable templating language.

# Theory

## Node.js

The app instance is used to register global functions that can now be used by the components within the application. For example:

- `app.get` will take the global variable and put it in the local file to be used.
- `app.listen` listens to actions taking place

`req` is an object containing information about the HTTP request that raised the event. In response to `req`, you use `res` to send back the desired HTTP response.

# Cheat sheet
- `cd ..` Navigate to a directory
- `ls -la` Shows the content of the current directory
- `npm init -yes` Shows the content of package.json
- `git add *` Add all in the current directory
- `git commit -m "message"`
- `git push`
- `git pull` Pulls everything from the git connected
- `git fetch`
- `git stach`
- `git checkout`
