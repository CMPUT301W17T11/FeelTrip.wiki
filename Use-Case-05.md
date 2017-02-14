Use Case:	05  

Name:	Edit existing mood event  

Participating actor:	Participant  

Goal:	Change the details of a mood event  

Trigger:	On the participant’s profile select an event to edit  

Precondition:	Participant must have an existing mood event and select an event to edit on their own profile  

Postcondition:	The details of the mood event will be changed   

Flow:  

1.	System open on main page showing mood events of the participant and of events from users followed  

2.	Participant navigates to their profile page   

3.	Participant selects the event they want to edit  

4.	System load the existing mood event to show the details of the mood event  

5.	Participant edits the details of the mood event  

6.	System stores the entry if valid (non-empty)  

7.	System go back to the main page  

Exceptions:  

1.	If the participant does not have an existing event, then they cannot edit one.  

2.	If the picture is too large, throw an error  

3.	If the description is too long, then cut them off at the word limit.
