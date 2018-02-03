Name: Stephanie Retzke

Class ID: 31

Lab ID: 5-1

email: smrhfb@mail.umkc.edu

Code folder link [here](https://github.com/stefanista/InClassProgramming/tree/master/ICP3)

## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Partner: Venkata Akhila Krishna Atluri 

Class ID: 1

Lab ID: 5-1

email: vagq2@mail.umkc.edu

Link to wiki [here](https://github.com/akhilaatluri16/icp3/wiki)

# Nutrition Application

### Objective:

Create an application that displays the calories, total weight, and gives audio for a food item entered by a user.

### Features:

The application has a text field for entering text. The text appears in a box labeled Nutrition Information and it is easy to read. The calories and total weight of the food item are displayed. The pronunciation audio for the food item is displayed as an "Audio" link. Clicking the link opens a new tab and plays the audio.  

## Edamam Nutrition Api

I created an account and registered for edamam api credentials.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/edamamCredentials.png)

Then I began testing it in the browser, I wanted to understand what worked and didn't work when entering text. I found out that typing out the number one or using the numeral works.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/edamamJSON1.png)

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/edamamJSON2.png)

Once I understood it, I began working on the page. I took the source code 3 given and began editing it. I took out a lot of the extra stuff I didn't need like the other buttons, the social media links, the email related code, and the venue box where venue information appears.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/editSourceCode.png)

I began renaming elements in the HTML so that it would make more sense since the application is not for recipes.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/editSourceCode2.png)

I had hardcoded the input as a large apple and then I tested the api and html to see if I would get a result. 

https://api.edamam.com/api/nutrition-data?app_id=b80b3342&app_key=84d36ea17c2bdb172a2c3027a0b5705b&ingr=1%20large%20apple

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/apiCode.png)

I opened the inspect tool and looked at the console. My object had returned and the calories and TotalWeight matched the values displayed in the box.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/nutritionReturned.png)

I deleted the Facebook related code in home.js and changed the link to allow for variables. That way I had working AngularJS code for the api. I access the calories and totalWeight keys within the json object data1 and assign them to my own "calories" and "weight" keys.

`$http.get( 'https://api.edamam.com/api/nutrition-data?app_id=b80b3342&app_key=84d36ea17c2bdb172a2c3027a0b5705b&ingr='+ $scope.recipe +'' ).success( function (data1) {
            console.log( data1 );
                $scope.recipelist[0]= {

                    "calories": data1.calories,
                    "weight": data1.totalWeight
                };


        } )`

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/facebookDeleted.png)

In the home.html file I used the "calories" and "weight" keys on the object to get the calories and weight to display. They are in header tags < h4></ h4> because I preferred the larger font.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/htmlNutritionCode.png)

As I looked through the services.js file I realized I did not need any of that code for this application so I deleted the file.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/deletedServices.png)

Then I ran the code and it worked.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/nutritionApiWorks.png)



## Watson text-to-speech api

The first step I took was registering for watson api credentials.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/gotWatson.png)

I then decided to test my credentials to make sure they were working. I used the link below.

https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=7fe01a17-d7c8-4358-964d-7b13d57a5001&password= jLDbPj5bTqKg &text=“hello”

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/testedInBrowser.png)

Then I decided to integrate the api into my AngularJS code in the home.js file. For some reason trying to access it caused an authentication error because it said my localHost was not allowed. To work around this I had the url created for the api placed as a key value pair upon success and failure.

`$scope.getWatson = function () {
        $scope.urllist = new Array();
        var handler = $http.put( 'https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=b234d9a3-d86a-4476-9c56-07173e317489&password=0pmyS3pDPqUv&text='+ $scope.recipe+'' );
        handler.success( function (data1) {
            
            $scope.urllist[0]= {

                "watson": 'https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=b234d9a3-d86a-4476-9c56-07173e317489&password=0pmyS3pDPqUv&text='+ $scope.recipe+''
            };
        } )
        handler.error(function (data) {
            alert("There was some error processing your request. Please try after some time.");
            $scope.urllist[0]= {

                "watson": 'https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=b234d9a3-d86a-4476-9c56-07173e317489&password=0pmyS3pDPqUv&text='+ $scope.recipe+''
            };
        });
    };`

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/watsonCode.png)

Then in the home.html file I added the html for the Audio link to appear below the Calories and Weight. The _blank means the audio link will open in a new tab rather than the current tab.

`<a  href="{{r.watson}}" target="_blank">AUDIO</a>`

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/watsonHtml.png)

Then I tested the application. The edamam api still gives the calories and weight for the food item entered and now the watson api gives a link to the audio.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/audioLinkAppears.png)

Clicking the link opens a new tab and the audio plays automatically.

![](https://github.com/stefanista/InClassProgramming/blob/master/ICP3/Documentation/audioTab.png)

# Resources

[Edmam Api](https://developer.edamam.com/edamam-recipe-api)

[Watson Api](https://console.bluemix.net/registration/?target=%2Fcatalog%2Fservices%2Fapi-connect%3Fcm_mmc%3DEarned-_-IBM%2BCloud_API%2BEconomy-_-WW_WW-_-API%2BConnect%2BPDP%2BPricing%2BTab_ov49843%26cm_mmca1%3D000000WT%26cm_mmca2%3D10002833%26cm_mc_uid%3D06581119368715047921334%26cm_mc_sid_50200000%3D1504792133%26cm_mc_sid_52640000%3D1504792164)

[Source Code 3](https://github.com/stefanista/InClassProgramming/tree/master/ICP3/Documentation/CS5551-Tutorial-III)
 
