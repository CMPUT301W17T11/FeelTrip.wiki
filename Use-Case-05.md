###Use Case:	05.01.01  

Name:	Request another user to follow their mood event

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
  If the User has no mood events then the participant can not follow   
  If not connected to the internet, will not be able to request following

###Use Case:	05.02.01 

Name:	Grant another user permission to follow most recent mood event 

Participating actor:	Participant  

Goal:	Allow user to follow the participant

Trigger:	Participant open the side friend menu

Precondition:	Participant have existing following request  

Postcondition:	On success, participant will be followed by the corresponding user

Flow:	
  
1)	Participant grants a request to following their mood event

2)      System allow user to follow participant 

Exceptions:	  
  If not connected to the internet, will not be able to grant following

###Use Case:	05.03.01 

Name:	View list of most recent mood events of followed users

Participating actor:	Participant  

Goal:	View mood events participant is following

Trigger:	Participant is on main screen

Precondition:	Participant is following some user

Postcondition:	N/A

Flow:	
  
1)	Participant adds filter to exclude their own mood events
 
2)      System removes all mood events created by the participant from the list

3)      System updates the list on the main screen default in reverse chronological order
 
Exceptions:	  
  If the participant has no mood events that match the filter then nothing will be shown
  If not connected to the internet no events can be retrieved

###Use Case:	05.04.01 

Name:	Filter mood events to show only most recent week

Participating actor:	Participant  

Goal:	View mood event posted by users that participant follows

Trigger:	Participant chooses the main screen

Precondition:	Participant is following someone or posted a mood event

Postcondition:	

Flow:	
  
1)	Participant chooses "most recent" filter option

2)      System shows the list of mood events that occurred in the most recent week
 
Exceptions:	  
  If the participant has no mood events that match the filter then nothing will be shown
  If not connected to the internet no events can be retrieved

###Use Case:	05.05.01 

Name:	Filter mood list to show only events following with a particular emotional state

Participating actor:	Participant  

Goal:	Filter mood events by emotional state

Trigger:	Participant choose the main screen

Precondition:	There are mood events with the chosen emotional state

Postcondition:	Mood event will be updated

Flow:	
  
1)	Participant choose emotional filter option

2)      System show list of emotional state

3)      Participant choose one of the emotional state

4)      System shows the list of mood events that satisfy the filter
 
Exceptions:	  
  If the participant has no mood events that match the filter then nothing will be shown
  If not connected to the internet no events can be retrieved

###Use Case:	05.06.01 

Name:	Filter mood following list to show mood events with given text keyword

Participating actor:	Participant  

Goal:	Filter mood events by keyword

Trigger:	Participant choose the main screen

Precondition:	There are mood events with the input keyword

Postcondition:	Mood event will be updated

Flow:	
  
1)	Participant choose keyword filter option

2)      System shows the list of mood events that satisfy the filter
 
Exceptions:	  
  If the participant has no mood events that match the filter then nothing will be shown
  If not connected to the internet no events can be retrieved