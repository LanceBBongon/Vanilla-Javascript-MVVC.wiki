
# The document.getElementByID()

<code>document.getElementByID()</code>

This little bugger is a notorious pattern that tightly couples HTML references to JavaScript. It’s also often one of the hardest issues to debug, as these references can be scattered throughout the code—especially when using the functional programming paradigm. I often find myself staring at code for a long time, only to discover that a reference is out of place or that another document.getElementById() pointing to the same HTML element is no longer correct after changes were made to the HTML id.

## What is wrong with tightly coupled code?

Highly coupled code means different parts of your code depend heavily on each other. This causes several problems:

Harder to maintain: Changing one part often breaks or requires changes in other parts.
Difficult to test: You can't easily test components in isolation.
Less reusable: Code can't be reused in other projects or contexts.
Harder to scale: Adding new features or refactoring becomes risky and complex.


# The Solution!?

Place the JavaScript code that references the html in a single file.

Lets take a look.... We got our project files and folders here:
<pre>
│   index.html
│   style.css
│
├───applet
│   │   app.js
│   │
│   ├───Controller
│   │       TodoController.js
│   │
│   ├───Model
│   │
│   ├───UIView
│   │       TodoUIView.js
│   └───View
│
├───libs
│       .gitkeep
│       UIHandler.js
│
├───private
│
└───public
</pre>

Keeping it organized... What we need is app,js, and the folder UIView -> that contains -> TodoUIView.js... 
<pre>
│   index.html
│
├───applet
│   │   app.js
│   ├───UIView
│   │       TodoUIView.js
</pre>

Inside `TodoUIView.js` create a class 



<code>const todoUIView = new TodoUIView();</code>

Notes:
I have tried a lot of things, but ultimately, I have settled on placing the code inside app.js where a lot of the global instance, functions, and methods are stored.

By placing the 




The solution ~ couple them together in a class, and make them reusable throughout the rest of the program. 

By placing the code in html references to a uiview javascript file this enables the following:

* Centralizes UI element access and manipulation in one place.
* Makes your code more modular and maintainable.
* Allows you to change the UI implementation without affecting the rest of the code.
* Makes it easier to test and extend UI-related features.


