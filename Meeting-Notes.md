## Weeks

<details>
  <summary>Week 3 - 03 march 2022</summary>
  
## General
  Talk about the idea and which languages we will be using.
</details>

<details>
  <summary>Week 4 - 10 march 2022 </summary>
  
## General
  1. Correction on Processes (Diagram & Textual description): 
      *  Tasks ( between author and assignee )
      *  Invitation ( between owner and guest ) 
  2. Identify all the Requirements and the Usecases, then write a brief description for each.
  3. Find 4 most important Usecases, and write detailed descriptions and scenarios.

     For example,
      * Creating a household
      * Invite people
      * Accept the invitation
      * Add items
</details>

<details>
  <summary>Week 5 - 17 march 2022</summary>
  
## General
***FIRST ITERATION CHECK IN 2 WEEKS***

  Generate the documentation
1. ✅ Add a new view "Specification" : no diagram needed, but write a description of the project on NOTES.
2. ✅ Add descriptions to each package, diagram, elements.

## Feedback  
### On Gitlab
  1. ✅ **Use tickets**: record and tack the tasks. narrow topics 
     (ex. create a basics of class diagram: which one person can work for 2hrs.)
  2. ✅ **Milestones**: for each iteration + specific issues we need to do
  
### On Enterprise Architect

#### Processes  
**Invitation**: ok  
**Task**: there are some problems  
1. ✅ deadline met  
2. ✅ resolve task: the assignee can either reject or accept/complete.

#### Requirements
**Non-Funcional Requirements**:  
- NFR1 : Web application: which language are we going to use?  
- NFR2,3,4 can be deleted.  
- add a new NFR: there should be relational database which can store all the data.  

**Functional Requirements**:  
- FR 6,7 can be combined  
- FRs can be more simplified like FR9 for the consistence of scale.  ex) item management, energy consumption tracking  

#### Usecases  
**Actors**:  
1. ✅ add descriptions on each actor  
2. ✅ anonymous user? 
3. ✅ one user can own several households?  

**Usecases**:  
1. ✅ *Invitation:* we need a big change  
2. ✅ *Stock management:* delete Categorization  
3. ✅ *Stock management:* add a usecase for adjust/edit items
  
## What we need to do?  
1. ✅Add scenarios of 4 important Usecases on EA  
2. ✅ Create domain diagram.
3. ✅Create state machines. 

</details>

<details>
  <summary>Week 6 - 24 march 2022 </summary>

## Domain Model
### UML Class Diagram
1. ✅ Update Location. There can be Location of Location (e.g. In a room, which shelve...). Similar to Category.
2. ✅ In Energy Consumption, they user has to introduce the counter value, not the quantity.
3. ✅ Update the relationship between Membership and Household (one is enough.)
4. ✅ Create State Diagram for Membership as Invitation.
5. ✅ Create more State Diagrams
6. ✅ CREATE THE FIRST ITERATION PRESENTATION

***We need to create a PPT for the presentation for next week***

After the presentation, we should correct everything and create a PDF and upload on the Wiki.
[First_Iteration.pdf](uploads/c645acbb8285939b36901922e063d509/First_Iteration_v2.pdf)

</details>

<details>

  <summary>Week 7 - 31 march 2022</summary>
  
## Enterprise Architect
1. ✅ System architecture - UML Deployment Model
2. ✅ Create Database Model
3. ✅ Add notes to all elements in Database Model

## Presentation's feedback
[First_Iteration.pdf](uploads/c645acbb8285939b36901922e063d509/First_Iteration_v2.pdf)

### Business Process
1. ✅ **Invitation**: Anonymous user->Invited user, Invitation Rejected is done by the system.
2. ✅ **Task**: missing Creating a Task

### Requirements
1. ✅Needs to add more explanations on the documantation.

### Usecase Model
1. ✅ **Inviation**: Resolve an invitation can be done by only Logged User.
2. ✅ **Task Management**: Assign a task will be extend not a include to Create a task.
3. ✅ **Consumption**: need a usecase to track and set the date when we notify the member about the update the energy consumption.

### Domain model
1. ✅ Multiplicity of Membership-household:one mandatory, User-membership:multiple.
2. ✅ Divide Consumption to tracking the actual consumption of energy and tracking the date for notification.

### State Machine 
1. ✅ **Task**: Change the association in the Active-Completed


***We need to comment everything and add scenario, then create/upload a documantation on Wiki by Sunday 18:00.***
</details>

<details>
  <summary>Week 8 - 07 april 2022</summary>
  
***3 weeks until the 2nd iteration****
### Feedback on the first iteration  
#### ✅ Presentation and submission
#### ⌛ Specification
1. ✅ Covers the main idea of the app and its main functions
2. ⌛ More to be specified in the **individual models**

####  ✅ Process
1. ✅ Invitation
2. ✅ Task  
    - Two separate descriptions			
    - The second description gives an example which is **not matching the process** itself

#### ⌛ Requirements
1. ⌛ Functional requirements:  
    - Missing more details for some functionalities
2. ⌛ Non-functional requirements:
    - Missing more specific details to allow their verification

#### ⌛ Use cases
1. ⌛ permissions mentioned in several functional requirements not reflected in the actors nor preconditions
2. ⌛ various details in use cases not reflected in other models
3. ⌛ scenarios usually do not describe details of the actions - buttons to click, fields to fill, values to validate
4. ⌛ detailed use cases do not form any complete functionality - 1-2 use cases from different areas

#### ⌛ Domain model
1. ⌛ missing various details from other parts of the model
    - permissions
    - periodicity of tracking
    - ...

#### Total clasification
**12 points / 15 points**  

### Feedback on System Architecture
⌛ We need to change a lot.  
⌛ SQL is not inside of Tomcat.

### Feedback on Domain Model  
⌛ We need to synchronize with the actual code. 

### Feedback on Implementation  
⌛ We don't need to use API, but just use database directly from web.  

### TODO by next week: 
✅1. Package diagram *(Architecture > Architecture diagram)*  
✅2. Class diagram   *(Design Model > household)*

</details>

<details>
  <summary>Week 9 - 14 april 2022</summary>
  
***📆 2 weeks until the 2nd iteration***  
At least household management part should be implemented. high level Architecture, Database model are required.

### TODO by next week: 
1. ⌛UML sequence diagram *( Communication Model )*  

</details>

<details>
  <summary>Week 10 - 21 april 2022</summary>
  
***📆 1 week until the 2nd iteration.***  

### TODO for 2nd iteration: 
1. ✅Implementation - creating/deleting a household, Invitation, joining/leaving a household.
2. ✅On EA - System Architecture, Database model, Architecture for package model + synchronization with the implementation.
3. ✅PPT 


</details>

<details>
  <summary>Week 11 - 28 april 2022</summary>
  
## 2nd iteration feed back:

### About PowerPoint:

#### Database model:
1. ✅ Multiplicity of Authority entity should be 1..* 
2. ✅ We should add a new entity Role to store the role of each member of the house, and also access right of them  
      (*It will be associated with Membership entity one-to-many*). 
3. ✅ Add a column State to the entity Membership (for example, active/waiting)??
4. ✅ Foreign keys should be not null. Email should be not null.
5. ✅ UserID should has a type of number, not varchar.

#### Package model:
1. ✅ Controller is dependent on Server.

#### System Architecture:
1. ✅ Rename SQL -> PostgreSQL, PostgreSQL -> Household


### About Application:
1. ✅ Use an exact match Search to find a user to send an invitation. Exposing all the users is not good.
2. ✅ Deleting Membership instead of Household when a user leaves a household.
3. ❎ JPA Repository?? Not clear.


✅ Submission of the documentation is by **Sunday 18:00**.

</details>

<details>
  <summary>Week 12 - 05 may 2022</summary>  
 
***📆 2 weeks until the 3rd iteration***  
***Full implementation of the application is required.***

## Feedback
### About Enterprise Architect:
1. Class model + descriptions
2. Sequence diagram + descriptions

Do those by next week, so that we can consult about it. 
</details> 

<details>
  <summary>Week 13 - 12 may 2022</summary>

## General
***📆 1 week until the 3rd iteration***
 
## Feedback 
### About Enterprise Architect:

1. Class Design model
2. Sequence diagram
3. Fix the feedback & add descriptions

### About Implementation:
Fix the problems from the 2nd Iteration.

*PowerPoint + Documentation*

</details> 