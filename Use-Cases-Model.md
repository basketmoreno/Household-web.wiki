# Definition
The purpose of a use case diagram in UML is to demonstrate the different ways that a user might interact with a system. Use cases define interactions between external actors and the system to attain particular goals. A use case diagram contains four main components: **Actor**, **Use case**, **Relationship** and **System Boundary**.

**Use cases**: Horizontally shaped ovals that represent the different uses that a user might have.

**Actors**: Stick figures that represent the people actually employing the use cases.

**Relationship**: A line between actors and use cases. In complex diagrams, it is important to know which actors are associated with which use cases.

**System boundary**: A box that sets a system scope to use cases. All use cases outside the box would be considered outside the scope of that system.

### Table of contents
1.  [Information System for Energy Consumption](#is-energy)
2.  [Information System for Invitation](#is-invitation)
3.  [Information System for Stock Management](#is-stock)
4.  [Information System for Task Management](#is-task)
5.  [Use Case Scenario: Add item](#uc-add-item)
6.  [Use Case Scenario: Add consumption](#uc-add-energy)
7.  [Use Case Scenario: Edit item](#uc-edit-item)
8.  [Use Case Scenario: Add task](#uc-add-task)

# How we applied?
### Information System for Energy Consumption <a name="is-energy"></a>
- add information of energy consumption
- delete registered consumption
- attach bills
- search consumption
- compare consumptions
- visualize consumption

![7._IS_for_energy_consumption](uploads/0d679a8aeb18f4e84e871272500a5086/7._IS_for_energy_consumption.jpg)

### Information System for Invitation <a name="is-invitations"></a>
- create a household
- send an invitation
- receive an invitation
- delete household
- quit household

![8._IS_for_invitation](uploads/e2832db5f1302e47bbc8d306528515ce/8._IS_for_invitation.jpg)

### Information System for Stock Management <a name="is-stock"></a>
- add an item
- add a photo of an item
- add detailed information for an item
- edit an item
- search an item
- delete an item
- update quantity of an item

![9._IS_for_Stock_management](uploads/c76baae5f5ec95cdc46e9d5e9b8d1def/9._IS_for_Stock_management.jpg)

### Information System for Task Management <a name="is-task"></a>
- create an task
- assign an task
- update a task
- delete a task
- find a task
- cancel a task
- resolve a task

![9.1._IS_for_task_management](uploads/19e0ac819bc88a02c716bf7fdb9341f7/9.1._IS_for_task_management.jpg)

## Use cases scenarios 

### Use case: Add an item in *Stock Management* <a name="uc-add-item"></a>

1) This use case starts when a user wants to add a new item (not modify quantity) into the household.
2) The user create the new item by giving it a title, basic description if needed, an  initial quantity (can be 0) and a category.
3) The System checks if an item with the same title is already created. 
4) In case an item with same title is already created, an error message is shown and the process is canceled.
5) If the item does not exist and nor the category, then **the system creates a new category** and saves this item in that new category.
6) In other case, the item is saved in the specified category.
- After the item is created, the user can change the image of the item and the System saves the picture.
- After the item is created, the user can change the quantity of the item to adapt it to the amount he/she has in the pantry, and the System saves this information.
- After the item is created, the user can change the description of the item, for example, by adding an expiration date, the nutrition information, recipes to use this product and other details.

### Use case: Add information of energy consumption in *Energy Consumption* <a name="us-add-energy"></a>

1) This use case starts when the User wants to add new data of energy consumption.
2) The User has to specify the category (electricity, water, gas…), select two dates to make a range (start date and end date) and specify the amount consumed.
3) The System saves this data, and for example, the system could try to make some kind of graph with the data inserted for this specific category in previous periods, or compared with other categories in the same time period.

- The User can attach the bills of the added consumption period.
- The System saves the data or documents attached, like a PDF copy of the monthly bill, so that the users can access this data whenever he/she wants to check it.

## Use case: Edit an item in *Stock Management* <a name="us-edit-item"></a>
1) System searches for the item. If the item doesn't exist, then we show an error message. In other case, we can continue.
2) The user can add or delete information from the item by adding a new description that kills the last one and updates the content of the description. The user can also add an expiration date, add a photo, increase quantity and decrease quantity.
3) The System saves the new data

## Use case: Create a task in *Task Management*<a name="us-add-task"></a>
1) The user gives a title to the new task
2) The System searches if that task already exists. If it exists, cancel the operation and shows an error message. In other case, it continues with the proccess of creating a task.
3) The Author (user that creates the task) should define a deadline to complete the task, provide a full description of the steps to complete the task succesfully.
4) The System will establish the status of this task as "Doing" or "In progress".
5) Any Assignee (user that has been assigned this specific task) can mark the Task as completed.
6) The Author will receive a notification to check if the task is really completed and this user will decide is closing the task with the status "Done" or "Completed", or instead, re-scheduling the deadline because he/she considers that the task is not fully completed.
7) In case the deadline is passed, a notification will be sent to the Author to decide if re-scheduling the task or changing the status as "Not completed" or "Not done" or "Undone".

# Resources
PDF with Use case scenarios description: [Usecases_Scenarios.pdf](uploads/d8e548a2e1088b41de4f635805be9148/Usecases_Scenarios.pdf)  
[Article: Use case diagram tutorial](https://creately.com/blog/diagrams/use-case-diagram-tutorial/)  
[Video: Use case modelling with Enterprise Architect](https://youtu.be/MBrjnc3zPg0?t=62)