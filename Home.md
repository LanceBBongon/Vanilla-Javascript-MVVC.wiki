Welcome to the Vanilla-Javascript-MVVC wiki!

This page is a demonstration on how to make an MVVC project using vanilla JavaScript for scalability and maintainability. 

#What does MVVC stands for?

MVVC stands for Model-View-View-Controller which is a software design that separates the program into manageable chunks in an effort to make it maintainable and scalable. 

* Model ~ handles all data related logic of the program. Anything related to the creation, read, update, and deletion of data.
  * Data can be any form of information, this can be your first name, lastname, age, and etc. 
  * If data needs to persist model has all the instructions on how to create, read, update, and delete data.

* View ~ handles all the user interface related items like buttons, text, and etc...
  * In the case of Vanilla-JavaScript-MVVC this refers to the references of the input such as `document.getElementByID()` which has a few states such us update the text of the input, handle events (i.e. button click), process incoming data type, and at times process outgoing data.
* View ~ handles all data related presentation logic. 
  * If you got data from model that needs to be displayed, and/or you need to dynamically create a user interface (i.e. buttons, input, checkboxes). This is where the view presentation logic resides. 

* Controller ~ handles the related aspect of user interaction with the program.
  * Every time users interact with the program events such as buttons being clicked, a mouse is hovering a certain area can be detected, it would need to get processed by the program, and the controller is the place that process such events.




