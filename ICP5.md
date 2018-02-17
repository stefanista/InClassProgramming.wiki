Name: Stephanie Retzke

Class ID: 31

Lab ID: 5-2

email: smrhfb@mail.umkc.edu

Code link [here](https://github.com/stefanista/InClassProgramming/tree/master/ICP5/Source/CS5551_Tutorial-V/CameraMapsApplication)

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Yuxi Mao

Class ID: 19

Lab ID: 5-2

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Darrin Yuhn

Class ID: 48

Lab ID: 5-2


# Google Maps Application

### Objective:

Create an android app that can display a user's current location on a map.

### Features:

The app has a simple interface, one button directs the user to the camera feature and the other "Display Location" button takes the user to the google maps page that displays their location using a blue circular marker.

### Steps:

I downloaded source code 5 from the google spreadsheet. When I opened and ran the app, I noticed that the display location feature currently only displays the location marker in Sydney, Australia. This is the default location.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/Sydney.JPG)

According to the Google API tutorial I needed to create and assign the GeoDataClient variables.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/GeoDataClientVariables.JPG)

But when I did that I noticed errors, this was because the build.gradle had the older version 11.0.4 and this version did not contain GeoDataClient. I needed to update it to 11.2.0

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/versionUpdate.JPG)

Now constructing the clients in the OnCreate worked.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/GeoDataClientOnCreate.JPG)

Next was to create a function to make sure that permission to use the user's location has been granted and if not, to ask the user for permission.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/getLocationPermission.JPG)

If the user didn't have location permissions allowed in their app settings. Then after asking for permission that response needs to be handled. The "onRequestPermissionsResult" function handles that response. If the user has given permission then the "mLocationPermissionGranted" boolean is updated to true. But I noticed an error, the Google API tutorial never mentions all of the variables that need to be created. I used the gitHub code I found to know all the variables I'll be needing to set this up and take care of those first. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/AllVariables.JPG)

Then the "onRequestPermissionsResult" function no longer had an error.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/onRequestPermissionResult.JPG)

Now it was time to work on the Google Map itself, but I skipped this part of the tutorial because I wanted to set up the location related functions first. I started with "updateLocationUI". It makes sure that permission has been granted and readies the map for the new location.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/updateLocationUI.JPG)

The "getDeviceLocation" function uses the "FusedLocationProviderClient" to get the last known location. Then it uses that location to set the latitude and longitude. The google map's camera is set to the location so that not some random location is being displayed on the map but the one where the marker is.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/getDeviceLocation.JPG)

Then I created the menu that if implemented would allow users to change their location. !!!!!!!!!!!!!!!!!!!!!!

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/getDeviceLocation.JPG)

This needed the "onOptionsItemSelected", "showCurrentPlace", "openPlacesDialog" functions.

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

Source Code 5 [here](https://umkc.app.box.com/s/ty2686izf7ca6z99tx5wlq1rskjcc3w1)

Solution to GeoDataClient Issue [here](https://stackoverflow.com/questions/45778310/android-studio-geodataclient-cannot-be-resolved)

Google API Tutorial [here](https://developers.google.com/maps/documentation/android-api/current-place-tutorial)

Google Maps Example on Github [here](https://github.com/googlemaps/android-samples/blob/master/tutorials/CurrentPlaceDetailsOnMap/app/src/main/java/com/example/currentplacedetailsonmap/MapsActivityCurrentPlace.java)



 
