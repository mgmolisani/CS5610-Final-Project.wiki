Class Diagram

![](https://github.com/mgmolisani/CS5610-Final-Project/blob/master/design/Class%20Diagram.png)

Sequence Diagram

![](https://github.com/mgmolisani/CS5610-Final-Project/blob/master/design/Sequence%20Diagram.jpg)

While these diagrams might not be completely inclusive of what a final project might end up including, they do give a good idea of the direction of this project.

Users are broken down into two categories, guests and hosts.  Guests simply attend events while hosts can create and update events as well. The other domain objects include events, activities, and event lists.  Events will have enumerated tags that can define them. Users have a many to many relationship with other users. They can follow many users to learn of their event attendance and many other users can follow them.  Users have a many to may relationship with events.  Many users can attend and event and events can have many attendees. Users have a many to many relationship with event lists.  A user can have many event lists that they create or follow and event lists can have many followers (but only one creator). Events have a many to many relationship with events lists. An event can be a part of many lists and a list can contain many events. An event has a one to many relationship with activities.  An event will have many schedules activities or maybe just a single activity but an activity will be specific to an event. Tags are an enumerated pattern to describe and find events similar to a genre in music. The users and events will use Instagram's API to add photos to their respective pages.  Viewing a profile will call APIs to show this information.  Creation is dictated by permission levels and saves will be added to the server. Updates will be saved to the server when requested.

***

I apologize for the less than perfect UML diagrams.  I found it easiest to use intelliJ for the class diagram but this did not translate well for the sequence diagram.  While it is easy to explain in words how I will communicate to the server to perform CRUD operations, it was not as easy to use the UML tool and learn it on top of other important work in the past two weeks. However, I believe the description supplementing it will give a clear idea of where I want to take this project.
