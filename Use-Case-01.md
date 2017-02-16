###Use Case:	01.01.01  

Name:	Add a new mood event

Participating actor:	Participant  

Goal:	Create a mood

Trigger:	Participant choose the create mood option

Precondition:	Participant knows what to input, mood description, picture, location, social situation, emotional state  

Postcondition:	On success, record will be stored and shown in personal profile   

Flow:	
  
1)	System open the create mood page  

2)	User input details for mood  

3)	System stores the entry if valid (non-empty)  

4)	System go back to the main page  

Exceptions:	  

###Use Case:	01.02.01 

Name:	Include emotional states

Participating actor:	Participant  

Goal:	Add emotional state to mood event

Trigger:	Participant choose the add emotional state option

Precondition:	Participant already in create mood page and knows what emotional state to pick  

Postcondition:	On success,the chosen emotional state will be stored in the mood event created

Flow:	
  
1)	Participant choose emotional state menu

2)      System show a list of emotional state

3)      Participant choose one emotional state from the list
Exceptions:	  

###Use Case:	01.03.01 

Name:	Show emoticons and color

Participating actor:	Participant  

Goal:	Add emoticon and corresponding color to the mood event

Trigger:	Participant choose a emotion option

Precondition:	Participant is on the create mood page

Postcondition:	On success,corresponding emoticon and color will be added to the mood event

Flow:	
  
1)	Participant choose an emotion option
 
2)      System references emoticon corresponding to the chosen emotion

3)      System references color corresponding to the chosen emoticon

4)      System add the emoticon and color to the mood event
 
Exceptions:	  

###Use Case:	01.02.01 

Name:	Include emotional states

Participating actor:	Participant  

Goal:	Add emotional state to mood event

Trigger:	Participant choose the add emotional state option

Precondition:	Participant already in create mood page and knows what emotional state to pick  

Postcondition:	On success,the chosen emotional state will be stored in the mood event created

Flow:	
  
1)	Participant choose emotional state menu

2)      System show a list of emotional state

3)      Participant choose one emotional state from the list
Exceptions:	  

###Use Case:	01.04.01 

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
