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

#Folder explanation 

📁 Breakdown of Key Folders
controllers/: Logic for handling user requests and coordinating responses (usually talk to models and render views).

models/: Database schema and interactions; often with MongoDB or SQL.

views/: Templates for rendering the UI (e.g., using EJS, Pug, or Handlebars).

routes/: Defines the URL endpoints and maps them to controller functions.

public/: Static assets like stylesheets, images, and html.

config/: Configuration files for database or environment variables.

app.js: The entry point of where the application is initialized.

