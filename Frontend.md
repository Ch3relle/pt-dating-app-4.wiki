* [Progressive Enhancement](#progressive-enhancement)
* [Prototypes in JavaScript](#prototypes-in-javascript)
* [Hoisting](#hoisting)
* [Higher Order Functions](#higher-order-functions)
* [Closures](#closures)


### Progressive Enhancement
Progressive enhancement is a methodology for web developers to focus on building a website with a strong foundation, which is still accessible while worrying about enhancements later on.

A project built on PE is easier to maintain for a web developer because it keeps the process simplistic.

Besides it being a good thing for the web developer it also works in the advantage of the user as they have the security that whatever device they use to visit your website, they'll still be able to interact with the content.

The way to use progressive enhancement is by using layers
The first layer of PE is HTML, your content. HTML includes elements such as text, foto's, audio, etc.
The second layer is CSS, the look of your webpage. CSS includes elements such as positioning, animations, etc.
The third layer is JavaScript, the interaction part of your website.

During my project, my user has to register to be able to use the app, and one of the questions during filling the form is giving your age. If I apply progressive enhancement, I'll start by creating a form with a label, input field and a submit button. In the next layer, I'll focus on the colour, the positioning, animation and/or a sliding bar. For the last layer, I'll make selecting an age more dynamic by adding a progress bar to indicate you're almost done with filling in the registration form.


### Prototypes in JavaScript



### Hoisting
The word 'hoisting' means 'to lift' or 'to raise'. In Javascript, hoisting pertains to variables and functions.
When you declare a variable you generally declare the variable and assign it a value, for example:

```javascript  
aWord = cat;
let aWord;
```

But that is not always the case, this is when hoisting come into play. You can 'use' a variable before declaring it, meaning: you can call a variable before declaring it (adding a var, let or const) and giving it a value.
You are 'lifting' a variable before it has been acknowledged.

```javascript  
let aWord;
aWord = cat;
```

When you run the code with that variable, JavaScript will essentially read the document from top to bottom. All the declarations on the page will be read, brought to the top and accessible to use.

Though hoisting is possible, it's not an ideal thing to do as it may cause errors when running your code, and if in the case of functions might slow down your webpage while loading, because functions take space.

Overall you'll want to avoid hoisting by assigning your variables a value, naming your functions and declaring variables inside functions.

### Higher Order Functions



### Closures



### Sources:  
Sam Dwyer, **Progressive Enhancement: What It Is, And How To Use It? — Smashing Magazine** - Smashing Magazine. Consulted on February 13 2020, from [https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)

**Hoisting - Woordenlijst | MDN** - MDN-webdocumenten. Consulted on April 11 2020, from [https://developer.mozilla.org/nl/docs/Glossary/Hoisting](https://developer.mozilla.org/nl/docs/Glossary/Hoisting)

**18: Hoisting in JavaScript Explained | What is Hoisting in JavaScript | JavaScript Tutorial** - YouTube. Consulted on April 11 2020, from [https://www.youtube.com/watch?v=ppMlvGMT2qE](https://www.youtube.com/watch?v=ppMlvGMT2qE)