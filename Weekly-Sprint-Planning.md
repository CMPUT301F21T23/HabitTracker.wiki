# 10/16/2021 Meeting

## Agenda

1. Assign initial tasks for each member to work on for the week, specifically UI, basic classes, maps/images, UML, firestore.

2. Communicate the general flow of the program and come to an agreement on basic logic.

3. Draw a rough outline of what we think UI should look like, color scheme, and screen transition

## Goals for 10/23/2021:
Merging of all UI: Nick

Image upload/display: Jie

Geolocation using google maps: Aparna

Database server connection/data models: Zarif

UML Diagrams/Basic: John

Object Classes(based on CRC): Paola

# 10/23/2021 Meeting

## Agenda

1. Discuss what each group member has completed/progressed on for their assigned task

2. General talk about where the project is headed based on completed work so far.

3. Discuss and assign new tasks for each member to work on, specifically, program back-end logic(habit list/freinds list/habit event list) and some extra features(progress/maps/login).

## Completed Goals:
Aparna: Done (working map in test app, current location, map markers)

Zarif: Done (firestore-collections, database test cases, backend database management)

Paola: Done (back end classes, on pull request,hash password)

John: Done (UML)

Jie: Incomplete (image upload/display)

## Goals for 11/2/2021:

John: Habit Event List Back End

Zarif: Friend Request List

Paola: Habit List / Habits for today

Jie: User/password login / logout; Fix the Profile page UI

Aparna: Continue on map UI / geolocation in database

Nick: Progress of a habit

# 11/2/2021 Meeting

## Agenda

1. Grading of part 2 feedback.

2. Question about CRC Cards format, same as class exercise?

3. Demo progress so far

## Completed

John: Done (Event List back end, change some format)

Aparna: Done (Map within app/ needs link with habit events)

Jie: Done (image mostly done, Profile logic done/needs back end)

Paola: Done (habit list)

Zarif: Done (Following/followers/requests still working)


URGENT ACTION ITEMS for FRIDAY DEADLINE (project part 3)

EVERYONE:
* UPDATES MOCKUPS
    * If you have made ANY changes to UI or created new screens, add them!!!
* EVERYONE CLOSE AND COMMENT YOUR ISSUES 
* UML
    * Update UML with the classes you’ve created so far.
    * Reverse engineer UML from CRC cards.
* COMMENT EVERYTHING
    * Comment your code in JAVADOC style
    * Do NOT need to generate an html file
* BE READY TO MERGE
    * Review any PRs assigned to you


INDIVIDUAL:
NOTE: for testing:
Intent testing should be performed for every covered activity
Unit testing should be performed per function.

* Aparna:
  * TESTING:
    * Intent testing for maps
    * Intent testing for sharing
    * Unit testing (JUNIT) for maps.
  * Merging:
    * Finish integrating maps with back-end. (Collab with John)

* Paola:
  * TESTING:
    * Unit testing for Habit-related functions (JUNIT)
    * Switching between home, list activity, detailed view, edit habit, add habit, activities (INTENT testing)
  * Functionality:
    * Finish Habits, editing and deleting, detailed view.
  * BACKLOG:
    * Create labels for risk assessment and story points. (This will count towards addressing TA feedback) 
  * CRC:
    * Update CRC to fit HAs feedback

* Nick:
  * TESTING:
    * Intent testing for bottom nav.
    * Progress diagram, unit test (JUNIT) and intent test.
  * GITHUB:
    * Add a one-line description of wiki pages in the "home"
  * Functionality:
    * Connect progress to back-end

* John:
  * GITHUB:
    * SET UP GITHUB ACTIONS
  * TESTING:
    * Unit testing surrounding Habit Events (JUNIT)
    * Intent testing surrounding Habit Events (edit view, add view, list view)
  * Functionality:
    * Incorporate Aparna's location changes. (Collab with Aparna)
    * "Title" of Habit Event should be the date + the habit it belongs to

* Jie:
  * Functionality:
    * Get Login working. Priority #1
    * Get Logout working. (Would be nice, not 100% necessary)
  * GITHUB:
    * Move MEETING MINUTES to Wiki
  * TESTING:
    * Intent testing for Login/Logout
    * Unit testing (JUNIT) for login page and logout

* Zarif
  * TESTING:
    * Database Manager unit testing (JUNIT)
    * Intent testing for FRIENDS in profile page (followers, following, etc...)
    * JUNIT for FRIENDS in profile page (followers, following, etc...)




_____________________

TESTING FAQ:
    * Do all test cases have to pass?
        * Nope, they only care about code coverage. Code coverage should be between 90-100%
    * If a feature hasn’t been developed, don’t write a test case
    * Things that aren’t finished are not expected to pass

_____________________

NOTES ON INDIVIDUAL'S PROGRESS:

* Zarif will push SharedInfo asap
  * Everyone else, pull the file and use it to avoid hardcoding username.

* Jie
    * Connect to database -> add a user document.
        * Add empty arraylist for followers, following, etc…
        * Populate username and password (password should be a hash)
    * Call setCurrentUser(username);
    * Bottom nav bar shouldn’t be there during login screen
    * Transfer user to home page when logged in.
    * User should be able to log out from “profile”
    * Delete decrypt stuff (see User class, it should just be one line)
    * Clear fields when user logs out.
    * DEADLINE: tomorrow night (Wednesday 11pm) everyone depends on this.

* Nick:
    * ideas:
        * 1: total amount of events  —> based on total count
        * 2: consistency —> ability to stick to plan (aka what you’ve been doing so far)
    * CONCLUSION: show graph. keep percentage, but add a little description to what description means.


* JOHN:
  * In the future (not for Friday) create a "detail view" activity, to view the details of a habit event.
    * Can you please make an issue for this John?

* APARNA:
    * Maps UI has been integrated, will continue to work with John to efficiently save captured location data.
    * Intent tests created to Sharing, Maps, Location
    * UML updates
    * Update habit event mockup on wiki Page




_______________________
DATABASE INTERACTION DISCUSSION:

When you’re getting something from the database, always check if it’s null.
User - initialize empty lists, pass onto hashmap. BE CAREFUL WITH MISSPELLING.
Habit and HabitEvent - it’s ok to have null fields/ null values.

# Meeting 11/6/2021

## Agenda

1. Recap on what we need to do better from Part 3 checkpoint, UML, CRC, testing.

2. Discuss improvements on current UI and logic, ex: progress, map, add habit event.

3. Discuss bugs found within the app, like map, deleting habit, the progress graph

4. Discuss changes needed in the database schema.

## Goals for 11/14/2021

Aparna: Fragment for a user to confirm location, remove intermediate map screen, pass data back Possibly change add event fragment to activity if too difficult. UML. (check compatibility)

John: replace all custom database functions with database manager, Make activity for details, UML.

Zarif: Sharing screen, sharing follower list, follower request

Nick: Progress part, mores stats, update view/edit screen, update firebase schema for progress, database manager test, UML. CRC.

Jie: Jie user unit test/ shared info, image update. Camera within app. static username in profile to set to the current user. UML.

Paola: replace database management functions in habit activity, delete habit events when deleting habit, testing habit, auto gen key for habit. UML. 

# Meeting 11/14/2021

## Agenda

1. Update on current Progress of recently assigned issues.

2. Discuss and assign remaining requirements to be done for next week

## Completed Goals

Aparna: Done, remove intermediate step, refined map location activity

John: updated habit event list to use DBmanager, added new habit event activity

Zarif: completed sharing, and UML

Nick: added progress stats, fixed github testing, fixed some wiki issues

Jie: unit tests done, image from library integrating

Paola: back end, testing

## Goals for 11/20/2021

Everyone: UML, intent/unit testing

Aparna: complete user stories related to location, intent testing for maps/other testing with John

John: habitevent add activity, testing DatePicker/Dateconverter/customHabitList, etc.

Zarif: update UI mockups, route to progress activity from sharing, profile bug #140

Nick: change order of habits, database manager tests, progress activity username

Jie: complete user story related to photos

Paola: auto gen key, public private habits, finish tests

# Meeting 11/20/2021

## Agenda


## Completed:

Nick: Done: database manager tests, change order of habits

Paola: Done: change title of habit to display field, fix habit event async errors

Jie: Done: image and camera working with database

John: Done: changed organization of habit events into habits, testing for date util/other util

Zarif: Done: updated UI mockups, sharing to progress logic, 

Aparna: Done: finished map activity

## For 11/27/2021

Everyone: JavaDoc (especially at top of class and onCreate()), CRC

Zarif: toast and info tag, UML

Jie: login info feed back (not toasts) and highlights in color on fail, test fields in middle buttons at bottom, buttons too wide, change buttons side by side. Logo above textedits, profile UI (move buttons down)

Aparna: link to new event activity, intent test habit events, logo for app/color of app, set logo on top of every screen, testing, UML

Paola: update habits UI, habit add/edit to activity, prefilled, view/edit screen, feedback to user

Nick: habit list view content, UML

John: make sure images work with new habitevents UI, move buttons down to bottom, feedback after adding an event.

# Meeting 11/27/2021

## Agenda

1. Progress on tasks

2. Final push for final deadline.

## Completed Tasks:

Aparna: Done: Ready for PR / logo 

Jie: Done: Feedback, Changed login screen, changed profile screen, waiting for logo

Zarif: Done: UML updated, Feedback in sharing done.

Nick: Done: Changed habit list view, 

Paola: Done: View/Edit, add screen

John: Done: habit event edit/add

## For Final Checkpoint

Everyone:
 UML, UI Mockups, Testing, Backlog, Create issues on TA feedback, CRC, Presentation

Merge PR Order: 

1. John
2. Aparna
3. Nick
4. Poala

Poala: delete habit bug where habit stays on home/list activities, add habit button

John: Scale image, UI colors, padding, remove back button

Jie Scale image, logo in profile, delete image in database(if time)

Aparna: Change logo color, remove top bar

Nick: change colors

Zarif: sharing screen text colors

