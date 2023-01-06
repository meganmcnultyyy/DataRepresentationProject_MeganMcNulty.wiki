# User Guide

My name is Megan McNulty (G00386997) and this is my User Guide for my MERN CRUD Application for the module Data Representation and Querying. 
I decided to go with a Study/Assessment Schedule to help students stay on top of their assessments. With details on assessment title, module, overview of assessment and when the due date is. Users can add new assessments, edit and delete assessment stored in the Mongo Database that is connected. 

## All Assessments Page:
Displaying from the URL's
![image](https://user-images.githubusercontent.com/58346271/211001046-048be703-7426-4665-a693-08e4d3e91ec2.png)
![image](https://user-images.githubusercontent.com/58346271/211001088-baa3404a-c111-4106-8429-68dff3d91a2b.png)

![image](https://user-images.githubusercontent.com/58346271/210997269-6eb8b48b-2b18-4d73-b588-6833c520026a.png)
At the top is the navbar where users can select All Assessments which will all the All Assessments component to be displayed and New Assessments which will call the create component to be displayed. 
Under this, it displays my All Assessments component. It displays to the user all of the assessments that are present in the Mongo DB that is connected.
Each assessment listing is pulled from the assessment listing component which includes a bootstrap card with the heading, module, overview and due date inputs being displayed. Each API will include these JSON key value pairs.
This is also where assessment listing can be deleted and edited. Once delete is clicked it will call the deleteAssessment function.
If the user wishes to click the edit button, the editAssessment component will be shown. 

![image](https://user-images.githubusercontent.com/58346271/210999098-b327a7b5-f93b-41c3-a4bf-f191c1555a07.png)

Once clicked the path will change to localhost:4000/api/assessment/:id. ID being the id of the assessment listing in the mongo database. 
![image](https://user-images.githubusercontent.com/58346271/210999253-155c4c8c-1131-4fa2-b44b-a4e405c4b2fd.png)

I will add Edited to the heading of the assessment. Once the edit assessment button is clicked axios is used to edit the fields in the database and navigates the user to the all assessments component which now be displayed for the user. 
![image](https://user-images.githubusercontent.com/58346271/210999215-f4df38ce-4ff6-4050-84b8-c2bb8900223d.png)

Here is the assessment listing displaying after being edited. 

![image](https://user-images.githubusercontent.com/58346271/210999171-2c4112b1-8c55-4e16-a008-be9af7e9b414.png)

 
