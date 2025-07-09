# Project Set-up Introduction
Before getting into all the coding of MVC. I wanted to emphasize the creation of the project because what good is a maintainable and scalable program when organization of files and folders aren't well organized can lead to a time-consuming affair. 

# Project Requirements
In order to follow along with this project you would need the following program
* Chrome
* Visual Studio Code

# Choosing your project location
Now it doesn't really matter where you store the project folder. I'm storing mine in desktop, and you can do the same and store your project into the desktop folder if you want. 

Below is a snapshot of how I organized my project folder.

<pre>
───Vanilla-Javascript-MVVC top-level folder
    │   index.html file
    │   License file
    │   README.md file
    ├───applet folder
    │   │   UIView folder
    │   │   View folder
    │   │   Controller folder
    │   │   Model folder
    │   │   applet.js file
    │   │
    │   ├───add_number_to_list folder
    │   └───edit_number_from_list folder
    ├───libs folder
    ├───public folder
    └───config folder
</pre>

# 📁 Organization of folders explained.

controllers/: Logic for handling user requests and coordinating responses (usually talk to models and views).

models/: Database schema and interactions with storage or data. Handles CRUD ~ create, read, update, and delete.
 * Create: Adding new data records to a storage system.
 * Read: Retrieving existing data from a storage system.
 * Update: Modifying existing data records in a storage system.
 * Delete: Removing data records from a storage system. 

views/: Templates for rendering the UI works in conjuction with controller.

uiviews/: handles html references (i.e. document.getElementByID(), and is the first line of defense when it comes user data validation.

routes/: Defines the URL endpoints and maps them to controller functions.

public/: Static assets like stylesheets, images, and html.

private/: Custom functions for the purpose of authentication, logging, and etc... Anything that isn't meant for public to be viewed upon

config/: Configuration files for database or environment variables. If you got any API keys or sensitive information this goes here.

app.js: The entry point of where the application is initialized.

