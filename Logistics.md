## Overview

The Logistics feature empowers you to make the most economical choices possible when performing your move. This feature utilizes the items in the [Move Inventory](Inventory), Distance information calculated from two addresses by the Google Maps API and the [Load Plan](Load Plan) Generation Algorithm to fully calculate the cost and number of trips a move will require for each available moving truck.

This feature consists of two main screens:

- The Address Input screen, where you will specify the start and end point for your move.
- The Truck Selection screen, where a variety of available trucks will be displayed to you, along with the total cost for each truck and number of trips a move will take with each truck.

## Address Input

After tapping the "Logistics" button on the [Main Menu](Main Menu), you will be brought to the Address Input screen. Enter the street number, street name, city and state for both the start and end point of your move, then tap the "Calculate" button to continue with the Logistics process. 

ZIP codes do not need to be entered.

![logistics_1_to_2](uploads/f753542f11de6ee8148b9e09a19fd46e/logistics_1_to_2.png)

_An example of the Address Input screen before and after a starting and ending address have been input._

## Truck Selection

Once the starting and ending address have input and "Calculate" has been tapped, the Truck Selection screen will appear.

On the Truck Selection Screen, the following information is available for each truck:

- The company offering the truck and the truck's dimensions
- The number of trips required to complete the move (number of loads x 2)
- The total distance that will be driven during the move (number of trips x distance from start to end address)
- The total cost of the move, including flat rental fees per day (assuming 3 truck loads will be completed per day) combined with the mileage cost. (cost per mile x total distance)

Note that there may be more options that can be shown on the screen at once. You can swipe up and down to scroll through all of the available options.

The total number of items being moved is also shown on this screen to provide context for the number of trips and prices.

![logistics_3](uploads/66330ac0bbc94defd3107294b9e8b74b/logistics_3.PNG)

_An example of the list of available trucks and the information for each._

## Viewing the Load Plan

The [Load Plan](Load Plan) for each available truck can be viewed by tapping on the entry for that truck.

![logistics_3_to_54](uploads/7e591be1f5e1fc33eb0edec26593a555/logistics_3_to_54.png)

_Tapping an entry in the list of trucks will bring you to the Load Plan view._

| [User Manual](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/User-Manual) | [Back to Home](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/Home) |