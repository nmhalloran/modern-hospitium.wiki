# SAMPLE SCHEMA

###  `users` 

  | column_name | type | details |
  | ---- | ---- | ------- |
  | name | string | null: false, unique |
  | password_digest | string | null: false |
  | session_token | string | null :false | 
  | hobbies | string | allow_nil: true |

Association: <br/> 
  -has_one: home_location; <br/>
  -has_one: current_location;<br/> 
  -has_many: received_reviews;<br/> 
  -has_many: given_reviews;<br/> 
  -has_many; upcoming_bookings;<br/> 
  -has_many: traveled_locations;<br/> 
  -has_many: possible_events through current_location;<br/> 

### `locations` 

  | name | type | details |
  | ---- | ---- | ------- |
  | name | string | null: false |
  | latitude | float | null: false |
  | longitude | float | null: false |
  | user_id | integer | null: false |

Associations: <br/> 
  -belongs_to: host;<br/>
  -has_many: upcoming_travelers;<br/> 
  -has_many: hosts;<br/> 
  -has_many: events;<br/> 
  -has_many: local_destinations;<br/> 

### `events` 

  | name | type | details |
  | ---- | ---- | ------- |
  | name | string | null: false |
  | date | dateTime | null: false |
  | type | string | nothing |
  | recurrent | bool | null: false | 
  | location_id | integer | null: false |
  
Associations: 
-belongs_to: location; <br/>
-has_many: possible_attendees;<br/>
-has_many: confirmed_attendees;<br/>

### `reviews` 

  | name | type | details |
  | ---- | ---- | ------- |
  | body | string | allow_null: true |
  | positive | bool | null: false | 
  | user_id | integer | null: false | 
  | traveler_id | integer | null: false |

Associations: </br>
-belongs_to: user; <br/>
-belongs_to: traveler;<br/>
-has_one: reply, through: traveler; <br/>
