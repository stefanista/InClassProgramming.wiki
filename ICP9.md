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

I downloaded source code 9 and altered it so that it would meet the objective. I went about changing the sign up view so that it asked the user for the correct information. First I added the editText field for the user ID.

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

In the index.js file I changed the insertData function so that it would grab data from the new input fields I had created Then it creates the json object to be entered into the database.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/inputData.JPG)

In the mongo.js file I needed to change the url so that the data would be inserted into my database and not the one from the tutorial.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/mongoURL.JPG)

With that added the rest of the pre-existing code should work. Next was the searching by phone number functionality. I created a searchData function in the index.js file. This function works similarily to the inputData function. It gets the input and places it inside a json object. Then it sends search to the 8081 port that the mongo.js file is monitoring.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/searchDataFunction.JPG)

I defined the post when search is sent and it then connects to the database. If it connects then the findUserWithNumber function is called.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/mongoSearch.JPG)

The findUserWithNumber function looks through the user collection for a document with the pnumber matching the one the user input. Then it prints to the console the data from the found document.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/findWithNumberFunction.JPG)

Now to run the application

Input is entered

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/inputEntered.JPG)

Console says the document was inserted correctly

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/insertionSuccess.JPG)

The document can be seen on the mLab website

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/mLabInsertedDoc.JPG)

Now the phone number from the last example is entered.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/phoneEntered.JPG)

And in the console the result from the search can be seen

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP9/Documentation/searchSuccess.JPG)


