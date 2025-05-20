Welcome to the Vanilla-Javascript-MVVC wiki!

This is the start of the wiki page mainly demonstrating on how to make an MVVC project using vanilla JavaScript for scalability, maintainability, and loosely coupled program.


# What does MVVC stands for?
MVVC stands for Model-View-View-Controller which is a software design that separates the program into manageable chunks in an effort to make it maintainable and scalable. 

## The model
* Model ~ handles all data related logic of the program. Anything related to the creation, read, update, and deletion of data.
  * Data can be any form of information, this can be your first name, lastname, age, and etc. 
  * If data needs to persist model has all the instructions on how to create, read, update, and delete data.

## The View
In the case of the two views used in vanilla JavaScript MVVC Architecture 

* ViewUI ~ handles all the references to HTML. This is where all the document.getElementByID() references are located. 
  * The reason why document.getElementByID() are placed in a specific JavaScript file is because of how document.getElementByID() and all the references to the HTML are highly coupled. Meaning making changes in one place can affect other places, whilst making the code base loosely coupled mean that making changes in one file doesn't affect all the other JavaScript file. 
  * ViewUI files can also validate user input and ensure that the specified requirements are processed before they are passed to the controller to handle. If for example you want to validate if the age is in a certain range, the code to place all of that lives in ViewUI.

* View or ViewModel ~ is the second View that handles all the logic of creating buttons, input, and how data from the model is represented.
  * If you got data from the model that needs to be displayed, and/or you need to dynamically create a user interface (i.e. buttons, input, checkboxes) this is where all the code would live. 

## The Controller
* Controller ~ handles the related aspect of user interaction with the program.
  * Every time users interact with the program events such as buttons being clicked, a mouse hovering in a certain area, or any event of an input are all coded in the controller.
  * Controllers are also where the lot of view and model interact with each other. 