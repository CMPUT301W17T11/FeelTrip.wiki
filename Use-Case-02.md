###Use Case: US 02.01.01

Name: Express reason for mood event

Participating actor: Participant

Goal: Participant attaches a brief reason for their mood

Trigger: Participant writes a description for the mood event

Precondition: Participant either creates or edits a mood event and adds a brief textual description

Postcondition: Event mood has a brief textual reason for their mood

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) Participant either creates a new event mood, or chooses to edit an existing event mood

4) Participant adds a textual description to the mood event (max 20 characters / 3 words)

5) System stores the entry if valid

Exceptions:
  If invalid then the system will not accept the entry/change

###US 02.02.01

Name: Add a photograph to a mood event

Participating actor: Participant

Goal: Participant attaches a photograph for their mood event

Trigger: Participant chooses to add a photo to the mood event

Precondition: Participant either creates or edits a mood event and chooses to add a photo

Postcondition: Event mood has an image displayed for their mood

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) Participant either creates a new event mood, or chooses to edit an existing event mood

4) Participant adds a photo to their mood event

5) System stores the entry if valid

Exceptions:
  If the photo is too big of a size then the system will not store it

###US 02.03.01

Name: Limit photo image size

Participating actor: System Administrator, Participant

Goal: Restrict the size of an image to be under 65536

Trigger: Participant chooses to add a photo to the mood event

Precondition: Participant either creates or edits a mood event and chooses to add a photo

Postcondition: Event mood has an image displayed for their mood if under or at the limit

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) Participant either creates a new event mood, or chooses to edit an existing event mood

4) Participant adds a photo to their mood event

5) System validates the image (Photo is at or under the byte size limit)

6) System stores the event if valid

Exceptions:
  If the photo is too large then the system will not accept it

###US 02.04.01

Name: Specify social situation of the mood event

Participating actor: Participant

Goal: Add extra detail to the mood event

Trigger: Participant chooses to add additional information to the mood event

Precondition: Participant either creates or edits a mood event and chooses to mention how many people they are with

Postcondition: Event mood has an information on the type of social event

Flow:

1) System open on main page showing mood records of participant and users followed

2) Participant navigates to their profile page

3) Participant either creates a new event mood, or chooses to edit an existing event mood

4) Participant adds information of the event, whether they were alone, with one other person, with two to several people, or with a crowd

5) System stores the entry

Exceptions: