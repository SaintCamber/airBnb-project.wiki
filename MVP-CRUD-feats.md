the first functionality implemented on the front end was adding a spot to the database a simple modal with a form to enter the information is opened upon clicking the button next to the profile dropdown menu, it has restrictions on it to disable the form if the info is in a bad format for the backend and displays errors sent from the backend in the event that they get passed those restrictions, deleting a spot is as simple as pressing delete than confirming the action ,updating an entry opens a similar modal to the creation one save for the fields being auto filled out with the old info,and reading the spots is done implicitly by viewing the home page you're greeted with a list of all the spots currently in the database.


next was the CRUD for making a booking. the creation of a new booking is housed on a given spots individual details page that contains a react-calendar component that has the fun ability to disable dates that already have a booking on them, which prevents most errors but the front end does ensure that reservations are at least 2 days long., deleting the bookings is done with a button and confirmation much like spots before it, updating them opens a modal that has a pair of calendar components allowing you to pick new dates this is implemented using the same restrictions as the creation of a booking


third Reviews were tackled the individual spots page has it's various reviews and their ratings dispayled along with the date they were created and the name of the user who posted them, this is accompanied by a display of the avg rating and number of reviews,updating and deleting reviews is done on a seperate page that holds all the current user's reviews for inspection.


the next feature I plan to add is allowing a user to upload their own images instead of having to use url's,hopefully using AWS but that's not set in stone just yet.

thee google maps api is also slated to be added so that when a user clicks on the state,city or country info for a spot they're taken to a view of the map in that area as well as any spots that may be close by as well.

