# Event Overview

The Event screen allows users to see tech events and add them to a schedule on their profile. You can also create new events and add them to the list. 

<img width="359" alt="Screen Shot 2022-06-06 at 5 46 54 PM" src="https://user-images.githubusercontent.com/70731703/172262891-b941d490-2800-4c25-a8e4-19bb72a7e1b0.png">

The database stores events and their details, while the scheduler pairs event ids with user ids, once again checked by Firebase's authorization. Selecting an event from the list will open the event detail view which shows all the details as well as a map with the location of the event pinned.

<img width="358" alt="Screen Shot 2022-06-06 at 5 47 20 PM" src="https://user-images.githubusercontent.com/70731703/172262921-004bd7d0-aa59-4ab4-9e12-f54410914622.png">

### Scheduling Events

Scheduling an event adds the user id and event id to a joined table, which populates the users profile screen. The idea is that users can sign up for an event and their profile will only show them the events they are considering attending. 