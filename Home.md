# Welcome to the eecs-3311-project wiki!

Timothy Lai, 
Muhammad Qassim, 
Aum Patel, 
Ali Amin and 
Quang Tran 

## Iteration 1
For Iteration 1, the customer of a sandwich shop can click on three types of sandwiches, and place an order. The app will generate a receipt for them, and will also attempt to make each sandwich with the current inventory of ingredients. If there are not enough ingredients for a sandwich the app will prompt the user to pick something else. 

To run the app: [download the runnable jar file](https://github.com/TimothyLai77/eecs-3311-project/raw/main/VirtualRestaurantAssistant.jar), and run. If it doesn't work, download the source code, and run from Eclipse IDE.
* Note: At least Java 18 is needed to run the .jar file. 

The code is separated into model, view, and controller packages. Model contains most of app (Sandwich classes, Sandwich factories, Inventory, etc.). The view package contains files related to the graphical user interface. The controller package contains code to communicate between the model and the view. 

The major code files:
* SandwichCreator
* OrderUIController
* Sandwich
* Inventory + MapInventory

[System Architecture Sketch](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Itr1_System_architecture_Sketch.png)

[UML Class Diagrams](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%202/iteration2_uml_diagram.pdf)

## Iteration 2

This iteration was the result of showcasing the MVP of the Virtual Restaurant Assistant, worked on an iteration 1 based on the clients initial needs and demands.

After showcasing the client wanted to add an additional feature in the product which was to highlight the most popular sandwiches of the day based on customer demand. This was done by adding empty database to log the sandwiches ordered by the app and highlighting the most popular choice on the introduction screen. 

The second iteration also consisted of implementing toppings choice to the customer ordered base sandwich. This was done by creating a second UI screen where the base sandwich choice was complimented by topping such as Veggie choice (Tomato and/or Lettuce), Sauce Choice (Ketchcup and/or Mayo), Cheese Choice (Cheddar and/or American). 

A major user story worked on was reimagining the manager side UI to streamline process of adding / modifying ingredients resulting in minimized user error. 

### Documentation

[System Architecture Sketch](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%202/updated%20sas.png).

[Updated UML Diagram](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%202/iteration2_uml_diagram.pdf)

[Original Iteration 2 Stories and Developer Tasks](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%202/iteration2_original_stories%20.png)

[Updated Iteration 2 Stories and Developer Tasks](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%202/iteration2_updated_stories_with_client_feature.png) 

### Running the App
* Download the VirtualRestaurantAssistant.jar from the root folder
* Setup the SQL Database (see below)
* Run the .jar file 
   * Note: At least Java 18 might be needed to run the file.

### MySQL database setup
There are two sql scripts provided, both will create the database the app will use and create the tables. 

databaseSetupProduction.sql will populate the tables with data, so the user can just order a sandwich. To manually add ingredients, run the above script without the `insert into` queries, then go to the manager page (bottom right of home screen)  within the app to add ingredients. 

The other script (databaseSetupTesting.sql) is used for integration testing. To set up database, check the comment section within the script for credentials. 

* [SQL Script Production](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/databaseSetupProduction.sql)*

* [SQL Script Testing](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/databaseSetupTesting.sql)*

The app is configured to use the database with the following credentials:
* Username: `root`
* password: `root1234`



\* The easiest way to run the setup scripts is to open MySQL Workbench. Navigate to File > Open SQL Script... > select the desired script > open > execute 



## Iteration 3
Almost all of the planned stories from iteration 0 have been implemented. We added icons to the ordering page for customers with dietary restrictions. We added ratings so the customers can leave their order feedback after they place the order. Finally we added randomized discounts. The manager can set the discount in the manager view page, and the customer will just get the discount applied at random. 
In addition issues brought up from our QA have also been resolved. We have implemented most of their feedback, although we couldn't fix one of their issues.

### Documentation 
* Anything that wasn't linked is probably in /Documentation/Iteration 3/

[Original User Stories](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/Original%20Stories.png)

[Revised User Stories](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/revised%20stories.png)

[System Architecture Sketch](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/System_Architecure_Sketch.pdf)

[UML Class Diagram](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/UML%20Class%20DIagrams.drawio.pdf)

[Refactoring Report](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/Refactor%20Writeup.pdf)

[Addressing our issues](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/EECS%203311%20-%20QA%20Bug%20Fix%20Report.pdf)

[QA report for Team2](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/Bug%20Report%20List%20for%20Team2.pdf)

[Finding Team 2's Bugs/Issues](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/Finding%20Team%202%20Bugs.pdf)

[Retrospective writeup](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/Software%20Design%20Retrospective-1.pdf)

[Manual Testing](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%203/Manual%20User%20Story%20Testing.pdf)

### Running the App
* Download the VirtualRestaurantAssistant.jar from the root folder
* Setup the SQL Database (see below)
* Run the .jar file 
   * Note: At least Java 18 might be needed to run the file.

### MySQL database setup
There are two sql scripts provided, both will create the database the app will use and create the tables. 

databaseSetupProduction.sql will populate the tables with data, so the user can just order a sandwich. To manually add ingredients, run the above script without the `insert into` queries, then go to the manager page (bottom right of home screen)  within the app to add ingredients. 

The other script (databaseSetupTesting.sql) is used for integration testing. To set up database, check the comment section within the script for credentials. 

* [SQL Script Production](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/databaseSetupProduction.sql)*

* [SQL Script Testing](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/databaseSetupTesting.sql)*

The app is configured to use the database with the following credentials:
* Username: `root`
* password: `root1234`



\* The easiest way to run the setup scripts is to open MySQL Workbench. Navigate to File > Open SQL Script... > select the desired script > open > execute 


