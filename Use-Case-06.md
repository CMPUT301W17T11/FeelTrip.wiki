###US 06.01.01

Name: Attach location to mood event

Participating actor: Participant

Goal: Add location to mood event

Trigger: Participant chooses to add a location to their mood event

Precondition: Participant has a valid location to add

Postcondition: Participant's mood event has a location added for additional information  

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) Participant chooses to create a new mood event or edit an existing one

4) Participant adds a location to the mood event

5) System saves the mood event

Exceptions:

###US 06.02.01

Name: See mood events of participant on map screen

Participating actor: Participant

Goal: Show the mood events on a map filtered by the participants mood history list

Trigger: Participant chooses to look at the map screen

Precondition: Participant has valid mood events that will appear on the map

Postcondition: Participant can see the mood events that match their filtered mood history list 

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to the map screen

3) System shows the mood events (with their emotional states) of the participant that has a location attached to them. Mood events will be coloured according to their emotional states

Exceptions:
  If the mood event does not have a location attached then it will not be shown

###US 06.03.01

Name: See all mood events by filter

Participating actor: Participant

Goal: Show mood events on the map screen that match the participant's filter

Trigger: Participant chooses to filter mood events by a filter on the map screen

Precondition: There exists valid mood events that match the filter

Postcondition: Participant can see the mood events on the map, both theirs and other users, that match their filter settings 

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to the map screen

3) Participant adds a filter to the map screen

4) System updates the map to show all valid mood events that match the filter

Exceptions:
  If the mood event does not have a location attached then it will not be shown

###US 06.04.01

Name: Show mood events within 5 km of participant

Participating actor: Participant

Goal: Show most recent valid mood events of every user within 5 km of the participant

Trigger: Participant chooses to filter mood events by most recent

Precondition: There exists valid mood events that match the filter

Postcondition: Participant can see the mood events on the map, both theirs and other users, within 5 km of the participant

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to the map screen

3) Participant filters by recent mood event

4) System updates the map to show all valid mood events that match the filter

Exceptions:
  If the mood event does not have a location attached then it will not be shown