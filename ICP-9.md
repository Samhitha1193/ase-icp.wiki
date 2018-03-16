# Welcome to the wiki page of ICP9!

## Objective:

* Create a new collection (database table) in your Mlab account and add a user
* Create a document and insert in to the databaseThe document should have fields as User ID, First Name, Last 
  Name, Mobile Number and City
* Perform a search on the database using the phone number and display the results

## Procedure:

Create an account in Mlab through https://mlab.com. mLab is the largest cloud MongoDB service in the world, hosting over a half million deployments on AWS, Azure, and Google. It hosts MongoDB databases.

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-15%20at%201.12.06%20PM.png)


Create a new Database, a DB user and set up a password.
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-15%20at%201.15.54%20PM.png)

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-15%20at%202.14.27%20PM.png)

Create a new Collection.
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-15%20at%202.14.59%20PM.png)

Create a js file having the code which connects to the Database. Give the URL your database from mLab account.
Also change the username and password to your DB user and password accordingly.
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-16%20at%201.22.06%20PM.png)

Code to insert a document into the database with the following fields: User ID, First Name, Last 
Name, Mobile Number and City
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-16%20at%201.19.58%20PM.png)

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-16%20at%201.19.37%20PM.png)

Write the code to search in the document using the phone number.

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-16%20at%201.20.07%20PM.png)


Once the whole code is ready, make sure to install mongodb,assert, bodyparser, cors, express in your directory from the Terminal using the following commands:
* npm install mongodb
* npm install assert
* npm install body-parser --save
* npm install cors
* npm install express --save

Run the icp9mongo.js using "node icp9mongo.js" command
The terminal output is shown as follows:
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-15%20at%203.05.02%20PM.png)

The document is inserted into the collection which looks like this:
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-15%20at%203.04.43%20PM.png)

Outputs from the front end:
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-15%20at%203.05.21%20PM.png)

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP9/documentation/Screen%20Shot%202018-03-15%20at%203.05.31%20PM.png)

