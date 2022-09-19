# Definition
Business process modeling is mainly used to **map a workflow** so you can understand, analyse and make positive changes to that workflow or process. Usage of diagram helps you to **visualize** this process and make better decisions.

# How we applied?
We analyzed our project and decided that it will have **two main processes**:
### Task Process
In this process, the user can **Create new task**, **Assign a task** to users from the same household with a date and time limit to resolve the task, finally, the creator of the task can **Resolve a task** once he/she checks that task has been accomplish succesfully.

*For example:*  
In a family, there are many small task that need to be accomplish in a household with different priorities. Taking the rubbish to the closest garbage container might have more priority than a task of cleaning the bedroom, since the rubbish can generate odors.
That is the reason why the tasks have a deadline to be completed, and if they are not completed then the System may send a notification to the user that created the task, so that the person can choose if re-scheduling the task for a later deadline or changing the status of the task as "Not done".

![image](uploads/cf3efd22f0f72ee7b76c43e36ebf9d30/image.png)

### Invitation Process:
In this process, we can **Send an invitation** to other users that are logged in the app or to anonyous users that are not yet logged in, but for accesing the household that they have invited to, they will need to log in the app. And the Guest that receives the invitation can either **Join the household** or **Reject joining the household**, but if the invited person doesn't accpet the invitation in 24 hours, then the invitation will be automatically rehected by the System.

*For example:*  
A user can create a new household (e.g. father or mother) which will change that user role to Owner, and to add the rest of the member (e.g. children), the Owner will have to send invitations to all the guest and if the accept then the whole household will be created, but lets say that one of the children forget to accept the invitation for more than 24 hours, then that specific invitation will be cancelled, and the owner will have to send a new invitation only to that guest.
After receiving the invitations, all the children will have to log in.

![image](uploads/cc87c23b72c882520be884b940869cc4/image.png)

# Resources
- [Business Process Modeling Techniques with Examples](https://creately.com/blog/diagrams/business-process-modeling-techniques/)  
- [Wikipedia: Business Process Modelling](https://en.wikipedia.org/wiki/Business_process_modeling)
- [Video: Business Process Modelling in Enterprise Architect](https://youtu.be/inNDphG3Sss)