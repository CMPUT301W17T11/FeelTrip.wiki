###US 03.01.01

Name: Unique username

Participating actor: Developer, Participant

Goal: Restrict the size of an image to be under 65536

Trigger: Participant chooses to add a photo to the mood event

Precondition: Participant either creates or edits a mood event and chooses to add a photo

Postcondition: Event mood has an image displayed for their mood if under or at the limit

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) Participant either creates a new event mood, or chooses to edit an existing event mood

4) Participant adds a photo to their mood event

5) System stores the entry if valid (Photo is at or under the byte size limit

Exceptions: