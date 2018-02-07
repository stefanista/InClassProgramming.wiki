Name: Stephanie Retzke

Class ID: 31

Lab ID: 5-1

email: smrhfb@mail.umkc.edu

Code link [here](https://github.com/stefanista/InClassProgramming/blob/master/ICP2/Weather.html)

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Yuxi Mao

Class ID: 19

Lab ID: 5-1

email: 

Link to wiki [here](https://github.com/akhilaatluri16/icp2/wiki/ICP2-Assignment)

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Darrin Yuhn

Class ID: 48

Lab ID: 5-1

email: 

Link to wiki [here](https://github.com/akhilaatluri16/icp2/wiki/ICP2-Assignment)

# Translation Application

### Objective:

Create an android app that can translate user input and display the translation.

### Features:

The app has a login screen for a user to login into to use the app. The translate page has two spinners with many options that the user can choose from. The first is to select their source language and the second is to select the language they want their text to be translated into. The text field is where they can enter their text to be translated and there is a convert button for them to submit their text. A log out button is located in the corner, a user can use it to log out of the app.

### Steps:

At first I used the JSFiddle Example [here](https://jsfiddle.net/meghanagabhushan/t0fn3a6h/) to learn how to use the api. 

I added the text fields for input to the HTML section of the JSFiddle. Then I changed the model and id for "state" and "city" respectfully.

`State<input type="text"  ng-model="state" id="state"/>`
 
`City<input type="text"  ng-model="city" id="city" />`

Then in the AngularJS I added a way to get the state and city entered by the user, and assign them to their own variables.

`var state = document.getElementById('state').value;` 

`var city = document.getElementById('city').value;`

Then lastly I edited the url for the api so that instead of having "MO" and "Kansas City" hard codded for the parameters. I put my state and city variables so that the url will change depending on what the user enters.

`$http.get('https://api.wunderground.com/api/36b799dc821d5836/conditions/q/'+state+'/'+city+'.json'`

After that the app worked.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP2/Documentation/JSFiddle.png)

# Webstorm

But I needed the app to work as a single page. I separated the page so that the HTML code was on its own by using the <html></html> notations. Now I had a large block of html code.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP2/Documentation/HTMLBlock.png)

If you look at the code above you will see a <style> </style> section. This is how I separated the CSS from the rest of the HTML code. It has specifications to create the grey box and stylize the text that will be appearing in the grey box.

There is a reference to the api within the HTML block in a <scrip></script> tag. The main AngularJS is in the image below. It too is within <script></script> to create an AngularJS block of code.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP2/Documentation/AngularJSBlock.png)

But simply copying and pasting what I had done in JSFiddle wasn't enough. I needed to make a few slight modifications to get it to work on Webstorm. I added this code so that the weather would be printed to the screen.

`<div class="weatherModule">`

        <p class="currentConditions" >

            {{ currentweather.html }}

        </p>

    </div>` 

I deleted the unnecessary icon code and I changed the degree symbol to the word "Degrees" instead. These were my last changes.

When I run the app in Internet Explorer, this is the first screen you see.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP2/Documentation/InitialScreen.png)

While writing the code I used the Console as a way to check to see if I was using the api correctly because I was having difficulty getting the temperature to show. Once I figured out what my mistake had been the app worked. After typing the State Code and City the Current Weather is shown in the grey box. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP2/Documentation/FinalScreen.png)



 
