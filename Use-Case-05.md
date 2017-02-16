###Use Case:	05.01.01  

Name:	Follow another user

Participating actor:	Participant  

Goal:	Send a request to follow another user

Trigger:	Participant open the side friend menu

Precondition:	N/A

Postcondition:	Follow request will be sent   

Flow:	
  
1)	Participant input user's name into friend search box  

2)	System show all users that match the input name  

3)	Participant select the exact user they want to follow  

4)	System send follow request to the user 

Exceptions:	  

###Use Case:	05.02.01 

Name:	Accept follow request

Participating actor:	Participant  

Goal:	Allow user to follow the participant

Trigger:	Participant open the side friend menu

Precondition:	Participant have existing following request  

Postcondition:	On success, participant will be followed by the corresponding user

Flow:	
  
1)	Participant grants a request to following their mood event

2)      System allow user to follow participant 

Exceptions:	  

###Use Case:	05.03.01 

Name:	View followed mood events

Participating actor:	Participant  

Goal:	View mood events participant is following

Trigger:	Participant is on main screen

Precondition:	Participant is following some user

Postcondition:	N/A

Flow:	
  
1)	Participant add filter to exclude their own mood events
 
2)      System remove all mood events created by the participant from the list

3)      System update the list on the main screen
 
Exceptions:	  

###Use Case:	05.04.01 

Name:	View mood

Participating actor:	Participant  

Goal:	View mood event posted by users that participant follows

Trigger:	Participant choose the main screen

Precondition:	Participant is following someone or posted a mood event

Postcondition:	

Flow:	
  
1)	Participant scroll through the list of mood events
 
Exceptions:	  

###Use Case:	01.05.01 

Name:	Edit mood

Participating actor:	Participant  

Goal:	Edit a mood event created by the participant

Trigger:	Participant tap on a mood event they want to edit

Precondition:	Participant is on the profile page

Postcondition:	Mood event will be updated

Flow:	
  
1)	System load all the information to the create mood page

2)      User modify the information

3)      System store the fields with the updated values
 
Exceptions:	  

###Use Case:	01.06.01 

Name:	Delete mood

Participating actor:	Participant  

Goal:	Delete a mood event created by the participant

Trigger:	Participant swipe left on a mood event they want to delete

Precondition:	Participant is on the profile page

Postcondition:	Mood event will be deleted

Flow:	
  
1)	System prompts for delete confirmation

2)      User choose "confirm" to delete

2)      User choose "cancel" to cancel

3)      System concatenate list of mood events removing the deleted mood event
 
Exceptions:	  
