# Welcome to the Tomodo' User Guide on Wiki!
## This app has 2 functionalities: To-do List & Paramodo Timer
## Database: MONGO DB ATLAS

_All of the code are my work 100% except The Paramodo timer count down part which will be mentioned down below_

### To-do List (Tasks & Sub-tasks)
**Tasks - CRUD**
1. Users can insert new tasks in the list
2. Users can update tasks' status
3. Users can delete a task from the list 
4. Users can see new task being updated in the list instantly

All creations, updates & deletions have a reload function so the interface changes according to the database.

_Creating A Task_
![add-tasks](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/6beb363e-6186-42ec-90c4-7cb8472992d2)
_Update A Task's Status & Delete A Task_
![update-status](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/63905a04-7f13-4578-a0da-4c9502eece40)


**Sub-Tasks - CRUD**
After implementing tasks & connecting to the database, I created a sub-task array in each task (with ID) in the model and pushed it to the database.
1. Users can insert new sub-tasks in each task
2. Users can update each sub-task's status
3. Users can update each sub-task's title
4. Users can delete a sub-task from the list 
5. Users can see new sub-task being updated in the sub-task list instantly
6. Indicator of which task is being selected

All creations, updates & deletions have a reload function so the interface changes according to the database.

_Creating a new sub-task_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/c053246f-adce-48db-934d-65df855113ea)
_Update sub-task status_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/65956feb-1815-44ac-b6bf-a601e16046ff)
_Update sub-task title_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/17cfb18e-7771-46dd-81fb-210ece8000db)
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/f0c7250b-b31e-43a1-a518-c7832567a428)
_Video indicating steps_
![add-sub-tasks](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/a3897b94-38df-4456-a03d-9292e446a5ca)
_Delete a sub-task_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/ded4ae97-ac7e-4c06-88d8-440342d6455f)
_Indicator of chosen task and different sub-task being shown_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/7913fd26-98fb-4ea0-96ce-8abaa0e2139d)
![delete-sub-task](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/af091d25-6d42-4874-a495-bd2027fe07bc)


### Paramodo 
**Timer count down**
I followed [this youtube video](https://www.youtube.com/watch?v=B1tjrnX160k) to implement the paramodo timer, this is just an add-on for my project because I always wanted to build a productive app for myself, as well as learning more about ReactJS so I think this will be helpful for my knowledge.

1. Users can set the work time
2. Users can set the break time
3. Start timer 
4. Pause/Play timer

**Music box channel**
I think lo-fi music really helps with boosting concentration so I have 4 different buttons to set 4 different YouTube's lo-fi music video, which is nice to play while having paramodo timer on.

1. Users can choose a channel by pressing the button
2. Play the embedded video

_Setting the work time and break time_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/d5ab5784-538b-430b-a1ca-c8aa59fcd2bf)
_Count down in work mode_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/ad747161-aadf-400e-9545-33a53e3bc926)
_Pause/Play button and different lo-fi music video (I set work time to 1min to demonstrate to you)_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/9c8bbc51-3bad-4af6-9216-792f3b12714f)
![paramodo](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/99840e58-8bef-4d9a-80b8-eec506364a15)

_Break mode: different color count down_
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/6a027c1f-a591-4031-8474-62b8550a01e3)
![break](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/df7c79d7-9ff3-4a14-a940-55db174c5165)

### Homepage
![image](https://github.com/minhtran365411/tomodo-reactjs/assets/60108497/5f979aa7-8a11-4ed7-b8a5-6ec41d033193)

Tomodo App is quite intuitive and easy to use, just explore yourself with the app.









