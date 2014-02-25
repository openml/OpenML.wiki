The high-level architecture of the website, including the controllers for different parts of the website (REST API, html, ...) and connections to the database.

### Code
The source code is available in the 'website' repository:
https://github.com/openml/website

### Folder structure
The PHP backend is written using CodeIgniter. This creates a folder structure under the 'openml_OS' folder which separates most of the backend code. The most important folders are:
- *config*: database connection, url routing, ...
- *controllers*: directs web traffic, makes sure the right data is loaded in PHP
- *helpers*: PHP helper functions
- *models*: data models, which load info from the database tables
- *views*: frontend elements