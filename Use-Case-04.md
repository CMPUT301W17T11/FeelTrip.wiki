###US 04.01.01

Name: Profile screen

Participating actor: Participant

Goal: See a list of mood events made by the participant

Trigger: Participant opens their profile page

Precondition: Participant has existing mood events

Postcondition: Participant can see a list of their mood events, sorted by date and time in reverse chronological order

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) System shows the mood events of the participant, default loaded to be in reverse chronological order of date and time

Exceptions:
  If the participant has no mood events, the profile page will be blank

###US 04.02.01

Name: Filter mood events by past 7 days

Participating actor: Participant

Goal: See a filtered list of the mood events of only the recent week of the participant

Trigger: Participant opens their profile page and sorts by past 7 days

Precondition: Participant has existing mood events

Postcondition: Participant can see a list of their mood events of the past 7 days
Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page and filters by past 7 days

3) System shows the mood events of the participant

4) Participant adds filter "past 7 days" 

5) System update the screen to show the filtered results

Exceptions:
  If the participant has no mood events, then nothing will be shown

###US 04.03.01

Name: Filter by emotional state

Participating actor: Participant

Goal: See a filtered list of moods by emotional state that the participant has made

Trigger: Participant opens their profile page and filters by emotional state

Precondition: Participant has existing mood events

Postcondition: Participant can see a list of their mood events, filtered by emotional state

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) System shows the mood events of the participant

4) Participant adds an emotional state filter

5) System updates screen to show the mood events that match the filter

Exceptions:
  If the participant has no mood events that match the filter then nothing will be shown

###US 04.04.01

Name: Filter by keyword

Participating actor: Participant

Goal: See a list of mood events made by the participant filtered by a keyword

Trigger: Participant opens their profile page and filters by keyword

Precondition: Participant has existing mood events

Postcondition: Participant can see a list of their mood events, sorted by keyword  

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) System shows the mood events of the participant  

4) Participant types words that will filter their mood events

5) System updates the screen to show only mood events filtered by the words entered by the user

Exceptions:
  If the participant has no mood events that match the filter then nothing will be shown