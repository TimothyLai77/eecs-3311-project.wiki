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

[UML Class Diagrams](https://raw.githubusercontent.com/TimothyLai77/eecs-3311-project/main/Documentation/Itr1_UML_Class_Diagrams.png)
