Name: Stephanie Retzke

Class ID: 31

Lab ID: 5-1

email: smrhfb@mail.umkc.edu

Code link [here](https://github.com/stefanista/InClassProgramming/blob/master/ICP2/Weather.html)

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Yuxi Mao

Class ID: 19

Lab ID: 5-2

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Darrin Yuhn

Class ID: 48

Lab ID: 5-2


# Translation Application

### Objective:

Create an android app that can translate user input and display the translation.

### Features:

The app has a login screen for a user to login into to use the app. The translate page has two spinners with many options that the user can choose from. The first is to select their source language and the second is to select the language they want their text to be translated into. The text field is where they can enter their text to be translated and there is a convert button for them to submit their text. A log out button is located in the corner, a user can use it to log out of the app.

### Steps:

I downloaded source code 4 from the google spreadsheet. When I opened the app I noticed that the GUI didn't load. The app used old methods for creating the interface so the GUI was having difficulty rendering.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/brokenGUI.png)

So I left the design view and went to the text view. Then I added the spinner code for my two spinners. These will display the language options.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/addedSpinnersGUI.png)

Then I ran the code to double check that my spinners were in the correct place. Because I put them in a linear layout and before the editText code. They appear above the editText field in the interface.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/spinnerWorks.png)

Then I went to the spinner documentation on the android studio website. Here I learned that I can create a string array in the string file and then I can use that array as the input for the spinners.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/spinnerDocumentation.png)

Then I took that spinner code and pasted it into my translate class file. I needed to fix some stuff because of the red text. I needed to import Spinner and ArrayAdapter, and create the string array.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/spinner1Code.png)

I went to the strings.xml file and created a string array of all of the languages. I named it language_array and each language was an item. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/spinnerArray.png)

I created the first spinner for the source language. Then using ArrayAdapter, the string array was adapted to the spinner item layout.

`Spinner spinner = (Spinner) findViewById(R.id.spinner);

        // Create an ArrayAdapter using the string array and a default spinner layout

        ArrayAdapter<CharSequence> adapter = ArrayAdapter.createFromResource(this,

                R.array.language_array, android.R.layout.simple_spinner_item);`

When the spinner drop down is clicked, the layout for that list needs to be set for the new adapter that was just created. Now the spinner needs the adapter to be set for it or the languages won't appear. It is set using the setAdapter method.

` // Specify the layout to use when the list of choices appears
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        // Apply the adapter to the spinner
        spinner.setAdapter(adapter);`

This is repeated for the second spinner with slightly different variable names used instead.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/spinner2Code.png)

Then I ran the program and the spinners were no longer empty and had the languages.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/spinnerArrayWorks.png)

Clicking on the triangle allows the user to see all of the language options available for selection.                                                                    

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/list.png)

And selecting the language causes the language to appear on the screen.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/spinnerSelection.png)

I created a getCode function and a temporary getCode2 function to test whether or not I was receiving the input selected by the spinner. And I let the value returned by these functions be "en" for english and "es" for spanish because I also wanted to see if my link to the api was working correctly. 

I used the `.getSelectedItem()` method and the `.toString()` method to get the language as a string assigned to my source and target variables. Then I passed these values into my getCode functions. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/fakeGetCode.png)

For debugging purposes I placed a breakpoint in each getCode function. I could see that the value for lang in getCode was "Azerbaijan" which matched the first spinner. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/debugSource.png)

I allowed the program to continue until it hit the second breakpoint. I could see that the value for lang in getCode2 was "English" which matched the second spinner. This means that the items are correctly being accessed and passed into the functions.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/debugTarget.png)

And if you remember, the return values for each of the functions were hard coded as english and spanish. Those values are correctly returned as the values for the variables used in the api call. The word "hello" has been translated to "hola".

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/debugWorks.png)

I decided to create a gigantic case statement in the getCode function. The language is passed as a parameter, the case statement compares it to each language case. When the correct language is found, the correct code is assigned to the variable code and the program breaks out of the case statement. Then the string assigned to code is returned.  

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/caseStatement.png)

The variables src and trgt have been assigned the codes returned by the getCode function. These are places in the api url as the source language and the target language we are translating it into. 

`String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?" +`

                `"key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +`

                `"c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +`

                `"lang="+src+"-"+trgt+"&[format=plain]&[options=1]&[callback=set]";//The API service URL`

I changed the values in the if statement to check to see if the input entered in the username text field is "Stephanie" and if the input entered in the password text field matches "Retzke".

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/newUsernamePassword.png)

When running the code this is the first screen the user is presented. I have entered the username and password.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/login.png)

After signing in the user is presented with this screen.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/translateActivity.png)

The user may select languages from the spinner options presented.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/selectLanguage.png)

Then enter the word to be translated and click the convert button to see the translate below in blue text.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/translate1.png)

### Resources:

Source Code 4 [here](https://github.com/stefanista/InClassProgramming/blob/master/ICP4/Documentation/CS5551-Tutorial-IV.zip)

Android Spinner Documentation [here](https://developer.android.com/guide/topics/ui/controls/spinner.html)

How to get Spinner selected Items is [here](https://stackoverflow.com/questions/10331854/how-to-get-spinner-selected-item-value-to-string)

How to create a case statement [here](http://www.downloadinformer.com/how-to-use-switch-statement-in-androidjava/)



 
