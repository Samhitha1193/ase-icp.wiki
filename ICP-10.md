# Welcome to the wiki page of ICP10 !

# NAME:SAMHITHA TUMMANAPALLI
# CLASS ID:45

# TECHNICAL PARTNER: SWATI SINGH
# CLASS ID: 38
Github link of Technical Partner: https://github.com/swati2917/ASE-ICP-S/wiki/ICP-10

## Objective:
Make changes to Heroku app:Change the webservice needed for your project and deploy it to cloud.

## Procedure:
Create a Heroku account
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-20%20at%208.15.09%20PM.png)
Download the Heroku CLI. Login to Heroku from the terminal and check for the git and node versions.
![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-20%20at%208.15.39%20PM.png)
Change the code to use another web service of the project.
Here we have used the Speech-to-text API which we have used for our project.
index.html file:

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%207.04.39%20PM.png)


SpeechRecognitionController.js:

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%207.04.52%20PM.png)


![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%207.05.24%20PM.png)

Server.js file:
Go to the directory where the project is present.
Run the code using the command "node server.js"

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-20%20at%208.16.01%20PM.png)

Once the app runs successfully on node, deploy the same app on heroku using the following commands:
* git init
* git add .
* git commit -am "icp10"
* git push heroku master

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%201.23.25%20PM.png)


![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%201.23.55%20PM.png)

The following app is created on Heroku.

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%206.37.09%20PM.png)

Some of the screenshots while pushing the app to the master:

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%201.24.44%20PM.png)


![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%201.24.56%20PM.png)


The app gets successfully deployed on Heroku.

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%206.06.05%20PM.png)


The web service we used records the audio and converts it into speech.
The output of our code is as follows:

![](https://github.com/Samhitha1193/ase-icp/blob/master/ICP10/documentation/Screen%20Shot%202018-03-23%20at%201.03.11%20PM.png)
