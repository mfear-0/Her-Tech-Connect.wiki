# Event Overview

The Event screen allows users to see tech events and add them to a schedule on their profile. You can also create new events and add them to the list. 

The database stores events and their details, while the scheduler pairs event ids with user ids, once again checked by Firebase's authorization. Selecting an event from the list will open the event detail view which shows all the details as well as a map with the location of the event pinned.

### Scheduling Events

Scheduling an event adds the user id and event id to a joined table, which populates the users profile screen. The idea is that users can sign up for an event and their profile will only show them the events they are considering attending. 