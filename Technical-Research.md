On this page, I will discuss my reasoning behind the different programs and plugins I will use to make the registration feature.

* [Code editor](#code-editor) 
* [Plugins](#plugins)
* [Templating engine](#templating-engine)
* [Packages](#packages)
* [Database](#database)
* [Code standards](#code-standards)

---

### Code editor
Before starting my project I had to get a different code editor. I previously used Brackets but had to change code editors due to the project. The following requirements that I had for my new code editor were: 
* ability to add plugins 
* availability of duel screen 
* a plugin like beautify, preferably beautify 
* a plugin like emmet, preferably emmet 
* customizable 

#### My choice
I ended up picking Atom. I honestly already had Atom in mind, because I've heard it's a good editor. I have classmates, who use it as well as teachers. It was also an option I had last year when I first started using HTML and CSS. I also know it has plugins like beautify and emmet, since like I said, it was an option when I had to pick a code editor for the first time.

---

### Plugins
Inside of Atom, you're able to download plugins. Plugins are essentially features/extensions you can use to add to say make your coding experience easier. Here are the following plugins I used during coding:

* [**atom-beautify**](https://atom.io/packages/atom-beautify): outlines code to clean up the overall look of your code.
* [**atom-html-preview**](https://atom.io/packages/atom-html-preview): previews html inside of Atom.
* [**emmet**](https://atom.io/packages/emmet): improves HTML & CSS workflow.
* [**platformio-ide-terminal**](https://atom.io/packages/platformio-ide-terminal): opens terminals inside of Atom.

---

### Templating engine
A templating engine is a way to use your static template files in your application.

With a templating engine, you can create layouts, which you then can use to include inside of your static webpage. These layouts are made up of partials, which you include inside of your static files. Partials are easy to adjust since you don't have to scroll through your webpage to make the change, but since it's a 'part' of a document you can just go to your partial and change it.

For my project, I looked for a templating engine to use to create my application. I decided to look at 3 well known templating engines: **EJS, Handlebars and Pug**. The most important requirement to me, when picking a templating engine, was for it to be easy to understand.

#### EJS (Embedded JavaScript)  
**Features of EJS are (according to their website):**
* Fast compilation and rendering
* Simple template tags: <% %>
* Custom delimiters (e.g., use <? ?> instead of <% %>)
* Includes
* Both server JS and browser support
* Static caching of intermediate JavaScript
* Static caching of templates
* Complies with the Express view system

EJS makes use of tags to input and output certain things inside of a static page. When you don't want to output something, say a '{' (curly bracket), you can do that by using `<% %>`. In this case, it will be: `<% { %>`

When including partials into a static file you have to use `<%- include('partials/partial.ejs'); -%>`

#### Handlebars
Handlebars uses an expression which are two curly brackets: `{{ }}`.
This expression is used to output and input content. According to Handlebars' website in order to use a partial, you have to 'register' with the following line: `Handlebars.registerPartial('partialName', '{{prefix}}')`. You can than include it by using `{{> partialName }}`

#### Pug
Unlike EJS and Handlebars, Pug doesn't use tags. Normally HTML makes use of tags(<> and or </>): Pug gets rid of those and just uses the word inside of the tag, for example:

**Static file**
```
<body>
<h2>A fairytale</h2>
<p>Once upon a time there was a prince...</p>
```

**Static file with Pug**
```
body
h2 A fairytale
p Once upon a time there was a prince...
```

When including partials you add `//-` in front of the location of the file you want to include inside of a static file. For example: `//- includes/head.pug`

#### My choice
I picked EJS. EJS was recommended during one of my classes, and I remembered thinking 'this seems do-able'. Which it was. I can keep my static file the same and only have to add tags in certain places where I want input or output. Pug to me looks a bit too bare without all of the tags, a bit disorienting. As a beginner with templates, EJS feels more secure. Handlebars is confusing to me, even looking through their documentation.

---

### Packages

* express
* nodemon
* body-parser
* express-session
* bcryptjs
* mongodb
* mongoose
* dotenv
* path

---

### Database
A database is a place where you store data.

* MongoDB Atlas

---

### Code standards