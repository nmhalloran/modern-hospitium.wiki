 USER SCHEMA: 

  | name | type | details |
  | ---- | ---- | ------- |
  | name | string | null: false, unique |
  | password_digest | string | null: false |
  | session_token | string | null :false | 
  | hobbies | string | allow_nil: true |

Association: 
belongs_to: home_location;<br/> 
belongs_to: current_location;
has_many: received_reviews;
has_many: given_reviews;
has_many; upcoming_bookings;
has_many: traveled_location;
has_many: possible_events through current_location;



Location SCHEMA: 

  | name | type | details |
  | ---- | ---- | ------- |
  | name | string | null: false |
  | latitude | float | null: false |
  | longitude | float | null: false |
  | user_id | integer | null: false |
  | event_id | integer | nothing |
  | destination_id | integer | nothing |

Associations: 
has_many: upcoming_travelers;
has_many: hosts;
has_many: events;
has_many: local_destinations;

+Events: 
+  name: 
+  type: 
+  date: 
+  belongs_to: location; 
+  has_many: possible_attendees;
+  has_many: confirmed_attendees;
+  is_recurrent?: bool;