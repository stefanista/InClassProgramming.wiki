Name: Stephanie Retzke

Class ID: 31

Lab ID: 5-2

email: smrhfb@mail.umkc.edu

Code link [here](https://github.com/stefanista/InClassProgramming/tree/master/ICP9/CS5551-Tutorial-IX)

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Yuxi Mao

Class ID: 19

Lab ID: 5-2

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Darrin Yuhn

Class ID: 48

Lab ID: 5-2


# Heroku Deployment

### Objective:

Deploy an existing application using Heroku.

### Features:

None 

### Steps:

I created a Heroku account and downloaded the necessary software. Then I began adding to an existing application. It was a web application so I added a package.json file. A start script was added as node.js server.js file and it depends on node express. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP10/Documentation/ackageJson.JPG)

Then I added a text file and named it procfile. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP10/Documentation/procfile.JPG)

Now it was finally time to create the server.js file that had been referenced. The file was set as Home.html because that is the first page displayed upon startup. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP10/Documentation/server.JPG)

I tested to see if it had been set up correctly with heroku by running it on localhost. It worked. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP10/Documentation/runsLocalhost.JPG)

Then I created the Heroku app using the command line.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP10/Documentation/createdHerokuApp.JPG)

And then successfully linked it to the master branch for the git repo created for it.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP10/Documentation/successfulMaster.JPG

And with that done, it had been successfully deployed and I could run it from this [link](https://sleepy-chamber-85451.herokuapp.com/).

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP10/Documentation/deployed.JPG)
