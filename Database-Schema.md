 USER SCHEMA: 

  | name | type | details |
  | ---- | ---- | ------- |
  | name | string | null: false, unique |
  | password_digest | string | null: false |
  | session_token | string | null :false | 
  | hobbies | string | allow_nil: true |

Association: <br/> 
  -belongs_to: home_location;<br/> 
  -belongs_to: current_location;<br/> 
  -has_many: received_reviews;<br/> 
  -has_many: given_reviews;<br/> 
  -has_many; upcoming_bookings;<br/> 
  -has_many: traveled_location;<br/> 
  -has_many: possible_events through current_location;<br/> 



Location SCHEMA: 

  | name | type | details |
  | ---- | ---- | ------- |
  | name | string | null: false |
  | latitude | float | null: false |
  | longitude | float | null: false |
  | user_id | integer | null: false |
  | event_id | integer | nothing |
  | destination_id | integer | nothing |

Associations: <br/> 
  -has_many: upcoming_travelers;<br/> 
  -has_many: hosts;<br/> 
  -has_many: events;<br/> 
  -has_many: local_destinations;<br/> 

Events Schema: 

  | name | type | details |
  | ---- | ---- | ------- |
  | name | string | null: false |
  | date | dateTime | null: false |
  | type | string | nothing |
  | recurrent | bool | null: false | 
  
Associations: 
-belongs_to: location; <br/>
-has_many: possible_attendees;<br/>
-has_many: confirmed_attendees;<br/>

Reviews Schema: 

  | name | type | details |
  | ---- | ---- | ------- |
  | body | string | allow_null: true |
  | positive | bool | null: false | 
  | user_id | integer | null: false | 
  | traveler_id | integer | null: false |

Associations: </br>
-belongs_to: user; <br/>
-belongs_to: traveller;<br/>
-has_one: reply; <br/>
