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


# MongoDB Web Application

### Objective:

Create a web application that saves user information using a Mongo Database and allows users to search for user information using a phone number.

### Features:

The app provides the user with an interface to enter their information to store in the database. The user has the option to search for a user's information using a phone number. It can be entered and submitted, the user information is displayed in the console.

### Steps:

UPDATE below WITH ACTUAL STEPS

I went about changing the sign up view so that it asked the user for the correct information. First I added the editText field for the user ID.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/useridHTML.JPG)

Then I added the editText fields for the phone number and city.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/phoneCityHTML.JPG)

With these changes made the view now look like this

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/SignUpView.JPG)

Now it was time to create the interface for the user to search by phone number. I placed it below the sign up interface. I made the ng-submit the searchData() function. This function will be defined later in the index.js file.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/searchHTML.JPG)

When running, the interface looks like this

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/SearchView.JPG)

This application uses a Mongo Database so I needed to sign up on mLab. Then I created the database and a collection called users.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/mLab.JPG)

Then I was taken to the secure page, the html for it can be found in the template secure.html . This is where the user can take and upload pictures to the Firebase database.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP7/Documentation/loginSuccessful.JPG)
