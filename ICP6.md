Name: Stephanie Retzke

Class ID: 31

Lab ID: 5-2

email: smrhfb@mail.umkc.edu

Code link [here](https://github.com/stefanista/InClassProgramming/tree/master/ICP6/Source)

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Yuxi Mao

Class ID: 19

Lab ID: 5-2

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Darrin Yuhn

Class ID: 48

Lab ID: 5-2


# Ionic Login and Registration Application

### Objective:

Create an Ionic application where users can register and then login.

### Features:

The app provides the user with the options to login or register. Login and registering uses Firebase authentication to ensure the user is using an email address and password length is a minimum of six characters. Firebase database is used to store user data, their first and last name. The interface is simple and after logging in the user's first and last name is displayed.

### Steps:

I created a blank project using ionic. Then I generated a Login page and a Register page. Once those were generated, I needed to add them to the app.module.ts file. I imported, declared, and defined them as components.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/saveInstance.JPG)

I also took this time to set up the firebase credentials.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/GeoDataClientVariables.JPG)

Then I created the interface on the home page which was two buttons, one to sign in and another to register. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/GeoDataClientVariables.JPG)

Sign in took the user to the login page and Register took them to the register page. I created these functions in the home.ts file. They used the navigation controller to navigate to other pages.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/GeoDataClientVariables.JPG)

The register page was several ion input fields for the email, first name, last name, password, and confirmation password. The "floating" is specified with the label because this is what allows the label to "float" above the input when the user clicks to enter input. The input type for the password input fields is "password" because this hides the text entered. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/saveInstance.JPG)

The button calls the registerUser() function when clicked. At first the function checks to see if the password and confirmation password are the same and if not it alerts the user of the error. If they match then it begins registering the user. A user is created using firebase authentication. If there is an error when authenticating. Then the error is caught and the user is alerted of the error. The error message is accessed and passed to the alert function to do this. If the input passes firebase authentication, the it is time to store the data in the database. This is done by using the first part of a user's email address as a "key" for the rest of their information. I get this by splitting the email string and assigning it to an array. Then only the first index of the array is passed to the createPerson function. I'll explain the function in more detail later. When that succeeds, the user is alerted that they were successfully registered.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/saveInstance.JPG)

The createPerson function takes several parameters: first name, last name, username, and password. Upon reflection I should have called password "key" because that's what it is. It is the key to be used for the database. The database reference is created for the "password" key and then the user's first name, last name, and username are set for that reference.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/saveInstance.JPG)

With that done, the result can be clearly seen by accessing firebase through your account.

The authenticated users

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/saveInstance.JPG)

The data in the Database

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/saveInstance.JPG)

The interface for the login page is similar to the register page. With input fields for the email address and password, but instead the button calls the signInUser() function.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/saveInstance.JPG)

In the login.ts file the singInUser() function is defined and implemented. It calls the firebase authentication api to check to see if a user exists with that username(email) and password. If there is an error, the user is alerted of the error similarly to how it was done when registering. If the user exists then the navigation controller navigates to the Tabs page.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/saveInstance.JPG)

The Tabs page is different because it is similar to the tab layout available when creating a new ionic project. 


### Resources:

Ionic Login and Register App Tutorial [here](https://www.youtube.com/watch?v=vPOF_DJJeF0&index=9&list=PLYxzS__5yYQng-XnJhB21Jc7NW1OIaqct)

Firebase Database Set up [here](https://javebratt.com/firebase-objects-ionic-2-app/)

How to display list items [here](https://javebratt.com/firebase-list-ionic-2/)

How to Split a String in Typescript [here](https://forum.ionicframework.com/t/how-to-split-string-in-typescript-ionic/74525)



 
