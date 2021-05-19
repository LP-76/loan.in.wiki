**Author:** Paul Rodriguez

# Overview

The Tips and Tricks features allows the user to search for useful advice for issues that may arise during the moving process. This feature is utilized in the [Move Inventory](Inventory).

# Searching for a tip

The user can navigate to the Tips and Tricks page through two methods. The first method is through the main menu of the Load.In Android Application.

![tipsAndTricksMainMenu](uploads/594f7e1d67053daf53125d3586baf3dd/tipsAndTricksMainMenu.png)

The second method is through the toolbar which is present on most of the Android Application user interfaces. 

![tipsAndTricksToolBar](uploads/9a20b6f2471b29820fa778c9133dc25a/tipsAndTricksToolBar.png)

In order to find a tip the user needs to utilize the search feature.

To start, the user can enter the keyword they are searching into the text box. 

![tipsAndTricksSearchBar](uploads/e4999e2f1db6795af9c81502def537d4/tipsAndTricksSearchBar.png)

Next, the user can press the "Search" button which will send the keyword from the Android Application to the [Web API](Web API).

![tipsAndTricksSearchButton](uploads/c3e9737465a45082cafd1e5314fe0bc8/tipsAndTricksSearchButton.png)

The [Web API](Web API) will then query the [Database](Database) for the keyword and if a match is found, the information will be passed to the Android Application. 

If multiple results are found within the [Database](Database), the Tips and Tricks user interface will update and provide the user with all the results. They will be able to see the article titles and choose the one they feel will help them the most.

![multipleResults](uploads/62723fea1fd41049870bc0604d81bf8e/multipleResults.png)

# Tips and Tricks Contents

**Article Title**

The article title contains a summary of what the tip will help the user do. If the user enters the keyword "heavy", the article title may be "How to lift and move a heavy box".

![articleTitle](uploads/cf47c7fa41b36b73f0316d2deced514b/articleTitle.png) 

**Article Media File**

The article media file is either an image or video file that helps the user understand the advice that the tip is explaining.

![articleImageFile](uploads/28a922cb623b94865ef410a8ce385791/articleImageFile.png) 

**Article Content**

The article content is a series of step by step instructions to help the user solve the issue that they are trying to solve. If the user enters the keyword "heavy", the article content may contain. "Ensure that you lift with your legs and not your back. Carefully grip the box and ensure that you have a good grip with both hands. Slowly begin to lift and make sure you are not straining your body." 

![articleContent](uploads/d30ab25802634b275ccf4ffb48987175/articleContent.png)

| [User Manual](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/User-Manual) | [Back to Home](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/Home) |