Searching actual is done entirely from the mongoose side of the application (unfortunately, due to time constraints). To build a large search feature would have been extremely difficult but this gives the bones and a good start. The search tab is one of the parts of the app all users can use. To search, simply click the search icon or go to the pages home url. If you want to search users, click users at the top (the default) or click events if you want to search events.

Users are searchable by public info:
1. username
2. first name
3. last name

Events are searchable by:
1. name
2. description
3. address
(Only public events are returned)

Search is limited in mongoose so text searches seem to return items that have at least one word in them from the search (e.g. a search of 'this that' would return 'this event' and 'that event' but not 'thisthat event' if that were their names)