Name: Stephanie Retzke

Class ID: 31

Lab ID: 5-2

email: smrhfb@mail.umkc.edu

Code link [here](https://github.com/stefanista/InClassProgramming/tree/master/ICP7/CS5551_Tutorial7_Plugin)

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Yuxi Mao

Class ID: 19

Lab ID: 5-2

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Darrin Yuhn

Class ID: 48

Lab ID: 5-2


# Ionic Login and Registration Application with Image Storage

### Objective:

Create an Ionic application where users can save images to the Firebase database after registering and logging into the application.

### Features:

The app provides the user with the options to login or register if they haven't done so. Login and registering uses Firebase authentication to ensure the user is using an email address and password length is a minimum of six characters. The Firebase database is used to store the images. The interface is simple and with clear register and login buttons and a camera button for the images.

### Steps:

I first downloaded source code 7 from the google spreadsheet. Then I created a Firebase application on Firebase.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP7/Documentation/newFirebaseApp.JPG)

Then I went to the index.html file to replace the Firebase credentials with my own.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP7/Documentation/firebaseHTML.JPG)

With that done I enabled email for authentication using the Firebase website console.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP7/Documentation/emailEnabled.JPG)

And I changed the database rules to allow authorized users to read from it.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP7/Documentation/databaseRulesAdjusted.JPG)

Now it was time to run the app. I registered with an email and a password at least 6 characters long.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP7/Documentation/loginInput.JPG)

The user was registered and I could check this by going to the Firebase console.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP7/Documentation/authenticationWorks.JPG)

Then I was taken to the secure page, the html for it can be found in the template secure.html . This is where the user can take and upload pictures to the Firebase database.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP7/Documentation/loginSuccessful.JPG)
