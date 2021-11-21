[[https://github.com/CMPUT301F21T23/HabitTracker/blob/main/doc/DatabaseSchema.png|alt=DatabaseSchema.png]] 

# Collections
There are the following collections that will manage HabitTracker data on Cloud Firestore.

## Users

This is the top-level collection
* following - this is a list of user ids that a user is following
* followers - this is a list of user ids that are following a user
* pendingFollowReqs - this is a list of user ids that the user has requested to follow
* pendingFollowerReqs - this is alist of user ids that have requested to follow a user
* hashedPassword - the hashed password attached to an user's actual password

## Habits

This is a subcollection of the Users collection.

## HabitEvents

This is a subcollection of the Habits collection.