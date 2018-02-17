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

This needed the "onOptionsItemSelected", "showCurrentPlace", "openPlacesDialog" functions. The "onOptionsItemSelected" gets the current place when the user clicks to get a place and calls the "showCurrentPlace" function. This function gets 
the nearby businesses and other locations, for example parks, to be listed as options for the user to choose from. The "openPlacesDialog" is the function that displays this list for the user. Once the user selects a place, this function displays a marker at that location.

Next I needed my "strings.xml" file to be updated for the messages to be displayed. 

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/getDeviceLocation.JPG)

And I needed a "custom_info_contents.xml" to contain the info window.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/getDeviceLocation.JPG)

Now it is time to set up the map. The "onMapReady" function sets up the Google Map, info window, and calls the functions to receive the location.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/getDeviceLocation.JPG)

And then lastly the instance needs to be saved with the "onSaveInstanceState" function. This function saves the current instance of the application so if the user were to exit the app but not close it, the instance would be saved. Then when the app was opened again, the instance would be recovered.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP5/Documentation/getDeviceLocation.JPG)

### Resources:

Source Code 5 [here](https://umkc.app.box.com/s/ty2686izf7ca6z99tx5wlq1rskjcc3w1)

Solution to GeoDataClient Issue [here](https://stackoverflow.com/questions/45778310/android-studio-geodataclient-cannot-be-resolved)

Google API Tutorial [here](https://developers.google.com/maps/documentation/android-api/current-place-tutorial)

Google Maps Example on Github [here](https://github.com/googlemaps/android-samples/blob/master/tutorials/CurrentPlaceDetailsOnMap/app/src/main/java/com/example/currentplacedetailsonmap/MapsActivityCurrentPlace.java)



 
