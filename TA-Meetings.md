# 10/26/2021 TA Meeting Agenda
## Attendance
 - yongquan
 - wielgus
 - Jie
 - aparna4
 - Zarif
 - Paola

## Agenda:
 - deliverables
 - Should we be able to capture current location and be able to manually enter the location.
 - Questions about management
  - Steps to follow when assigning work
  - Steps to follow when committing
  - Steps to follow when closing an issue
  - Wiki pages, expectations
 - Expectations for UML
 - Expectations after recent requirements changes.

## Conclusion
 TA answered requirement questions.

 TA recommended multiple meetings per week.

 We should only capture current location from within the APP.


STEPS TO FOLLOW WHEN ASSIGNING WORK:
* After work has been divided.
    * You must assign to yourself the issue(s) you will be working on.
    * If the issue already exists, assign it to yourself.
    * If the issue doesn’t exist. Create it. Follow the procedure detailed in the README.

STEPS TO FOLLOW WHEN COMMITTING:
* When you commit, (git commit -m “message #X”)
    * You should ALWAYS link your commit to an issue
    * Most of your commits should be linked to issues.

STEPS TO FOLLOW WHEN CLOSING AN ISSUE:
* After every action performed on an issue, make a comment on the issue explaining the action.
* When your issue is MERGED to dev, close it. ONLY CLOSE IT UNDER THOSE CIRCUMSTANCES.
* Make sure you check off any checkmarks in the issue you worked on. if it is closed. all checkmarks should be checked
* If your issue ends up not being merged, leave a comment saying what happened, why it was not merged, and close the issue.
* After your issue is closed, go to user page related to this issue. 
    * You should check off the issue from the checklist there.


WIKI PAGES:

Wiki Pages should include:

TA MEETINGS
* Attendees
	People That attended
* Agenda:
	Questions to ask to TA
* TODOS
	action items and things to be discussed next time


MEETING MINUTES
* MOVE MEETING MINUTES TO WIKI. TA WANTS TO SEE.
    * Jie can you please do this?


HOME PAGE
* Make this Page descriptive
* Say what each wiki page is and link to it
* WHO WANTS TO DO THIS. NEED TO ASSIGN SOMEONE.


FOR THE FINAL CHECKPOINT. YOU SHOULD BE DOING TEST DRIVEN DEVELOPMENT
* How?
* One person writes tests.
* ANOTHER PERSON writes the actual code. HAS TO BE A DIFFERENT PERSON


UML
Note, TA IS VERY STRICT ON UML.
Every little thing should be added. 
* If controller does functionality, they should be in UML.
    * BUT IF they do some functionality: (ie. they have members, they are part of the main logic)
        * Then, they should be added to the UML


FIX USER PAGES:
* Move checklist up.


# 11/2/2021 TA Meeting
## Attendance
 - yongquan
 - wielgus
 - Jie
 - aparna4
 - Zarif
 - Paola

## Agenda:
- Question about grading of part 2
  - Feedback for backlog
  - CRC EXPECTATIONS
- Demo
- Expectations for Project Part 3 Submission

## Conclusion

CRC is expected to be done in the form of cards:
Functionality: different function to implement within the class, basically the functions within this class.
Collaborators:  if habit is a collaborator, includes all attributes 
They expect a VERY DETAILED CRC, VERY different from expectations during lecture activities.

The group is planning to meet with the TA that graded our assignment to ask more questions

* Jie will put Meeting Minutes in Wiki.
* Paola will correct CRC cards
* Paola will create labels for points and risk assessment.
* The team will split up testing between themselves

# 11/16/2021 TA Meeting
## Attendance
 - yongquan
 - wielgus
 - Jie (online)
 - aparna4
 - Zarif
 - Paola

Agenda:
Demo day + feedback

Meeting Notes:
PRESENTATION NOTES
* Should have presented a video. Or gifs.
* Presentation is 100000% aimed at customer. Only show stuff that would be relevant to a customer.
    * ie. don’t spend time going over login screen, the user doesn’t care about all the error checking you’re doing.
* Our UI is “disgusting” make it prettier


TOP 3 UI PRIORITIES
* Color
* Arrangement
* Feedback

COLORS
* Make a logo
    * Don’t but “habit tracker” at the top bar. Put the logo there
* Play with color combinations


FEEDBACK
* Improve feedback to user
* After adding a habit 
    * Take user to habit detail view
* After adding a habit event
    * Take user to habit event detail view

LOGIN PAGE FEATURES:
* Important messages shouldn’t be a toast. They should be persistent
    * When a user inputs something wrong, make it noticeable.
    * ie. If the problem is they entered the wrong password, maybe paint the password field red. Up to you

ON LIST VIEWS
* Title of list should be a single word (or very few words).
* Title of list should stand out more.
* The list itself is too cluttered. Increase the padding/margins if you want to fit all that information in one go.
* Make the small test bigger, this is too small. Even if you have to scale all text up. The smallest text size is too small.
* Maybe indent the second line to make it distinct from the first line

HABIT DETAIL VIEW
* Edits detail
* Delete heading for progress (repeating words)
* Fit all days of the week in a single line
* Change date to start to “date”
* Scheduled heading reword.
* Centre “Habittracker”
* Move edit and delete buttons down.
* Put a tab that says “events”
    * Here put the list of habit events for this habit

LOGIN PAGE:
* Move everything to the centre. There is a lot of white space
* Maybe move everything down and put the logo on top?
* Buttons are way too wide. Make it not too small, not too large
* Give better user feedback. Red little tag under the edit text view that say’s what’s wrong.
* Change colours

PROFILE PAGE:
* Move everything to the centre. There is a lot of white space. ADD SOMETHING. ANYTHING. It’s too empty
* Maybe display a preview on followers following and requests
* Maybe show the name of the client BETTER. BIGGER. NICER. It’s so small right now

TIPS ON UI
* Should be compatible in many types of phones:
* Make font size dependent on size of button
* Make button size dependent on size of activity

HABIT EVENT DETAIL
* Padding to the left. Everything is too close to the left edge of the screen
* Image needs to be centred and possibly resized.

GEOLOCATION
* Centre to current location when you open the map
* Make it look so that it’s within out app.
    * Reduce the size of the Map

# 11/16/2021 TA Meeting
## Attendance
-TBD

Agenda:
Go over changes we made to the UI
Go over UML and CRC cards, check if we are on the right track
Ask question regarding unit testing and dealing with the database

# 2021-11-23 TA Meeting
## Attendance
 - yongquan
 - wielgus
 - Jie
 - aparna4
 - Zarif
 - Paola

* He gave us feedback on Github. If we have questions, we can leave a comment and our TA can ask our marker.
* Our sprint planning wasn't perfect but they didn't deduct marks. Latest sprint planning should be at the top, not bottom.
* We didn't focus on user stories, so we weren't following Scrum perfectly.
* UML should be in layers, and just in one page. We can use color coding.
* Our Github use with creating issues can be improved. Make issues even for simple bugs.
* Our UI is fine. Fix the issues he mentioned, and we're good. We just focused a lot on it last week since it was our presentation.
* Our final presentation is November 30. Make a presentation, and have videos within it. No live demos. Be prepared to do a live demo, but only do it when asked. 5-6 minutes. He thinks it's an in-person presentation, but they had some issues so it might change.