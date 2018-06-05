# Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `locations`
* `GET /api/locations` - returns locations index
* `GET /api/locations/:id` - returns location state: local events, hosts, and travelers
### `events` 
* `GET /api/events` - returns all local events 
* `POST /api/events` - creates new event
* `PATCH /api/events/:eventId` -edits an event 
* `DELETE /api/events/:eventID` -deletes an event
### `reviews` 
* `POST /api/reviews' - adds a review to the user. 

## Frontend Routes
* `/` - splash page
* `/login`
* `/signup`
* `/dashboard` -homepage once logged in
* `/locations` -Location index page. Shows all possible locations. MAY NOT IMPLEMENT.
* `/locations/:locationId` -location homepage. Shows local hosts, upcoming travelers, and events
* `/users/:userId` - user profile
* `/profile_edit` - edit users own profile.
* `/users/:userId/review/new` -brings user to new review form
* `/users/hosts/:locationId` -shows all hosts in a given location
* `/users/travelers/:locationId` - shows all travelers in a given location
* `/messages/:messageId` -BONUS FEATURE. MAY NOT BE IMPLEMENTED
* `/events/` -events home page. Pulls current location and upcoming trip location from dashboard 
* `/events/:eventId` -event show page

