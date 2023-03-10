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

[Updated UML Diagram](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%202/iteration_2_UML_diagrams.pdf)

[Original Iteration 2 Stories and Developer Tasks](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%202/iteration2_original_stories%20.png)

[Updated Iteration 2 Stories and Developer Tasks](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Iteration%202/iteration2_updated_stories_with_client_feature.png) 

### Running the App
* Download the executable .jar file [PLACEHOLDER]
* Download the SQL database setup script [here](https://github.com/TimothyLai77/eecs-3311-project/blob/main/databaseSetup.sql)
   * Username for database: `root`
   * Password for database: `root1234`
* Run the SQL script in MySQL Workbench
* Run the .jar file