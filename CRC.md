Class Name: Habit
Responsibilities: Stores information about a habit
Collaborators: HabitList

Class Name: HabitList
Responsibilities: Stores a list of habits
Collaborators: Habit

Class Name: HabitEvent
Responsibilities: Captures one completed occurrence of a habit
Collaborators: Habit, EventLocation

Class Name: EventLocation
Responsibilities: Stores the location of a habit event
Collaborators: HabitEvent

Class Name: EventImage
Responsibilities: Contains image metadata and data
Collaborators: HabitEvent

Class Name: User
Responsibilities: Stores a unique profile for a user
Collaborators: HabitList, HabitEvent

Class Name: FriendsList
Responsibilities: Stores users friended by a user
Collaborators: User

Class Name: RequestList
Responsibilities: Stores friend requests sent to a user.
Collaborators: User, FriendRequest

Class Name: FriendRequest
Responsibilities: Stores information from a user requesting to befriend another user. Can be accepted or rejected.
Collaborators: User, RequestList.