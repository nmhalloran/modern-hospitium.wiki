Upon first logging in. Default state:
```javascript
    entities: {
        users: {
            1: { 
                id: 1,
                username: "Nicholas Halloran",
                home_location: "Boston", 
                current_location: "San Francisco",
                has_couch: no,
                visited_locations: ["San Francisco", "Bratislava", "Prague", "Paris", "Istanbul"],
                scheduled_trips:[] 
                reviewIds: [1]
            }
            2: {
                id: 2, 
                username: "Nate Cunha", 
                home_location: "Manchester", 
                current_location: "San Francisco", 
                has_couch: yes, 
                visitedLocationIds: [415],
                scheduledTrips: [],
                reviewIds: [1]
            }
        }
        reviews: {
            1: {
                id: 1, 
                reviewBody: "Nate is the best!", 
                positive: YES ,
                hostID: 2, 
                visitorID: 1
            },
        
        locations: {
            415: {
                id: 415, 
                locatioName: "San Francisco", 
                eventIds: [3, 4]
                localPlaces: ["Golden Gate Park", "Marin Headlands", "Presidio"] 
                hostIds: [2]
            }
        }
        events: {
            2: {
                id: 3,
                eventName: "Hike up Mount Tam", 
                eventDate: "June 18",
                eventTime: "7AM"
            },
            3: {
                id: 4, 
                eventName: "Picnic in Dolores Park",
                EventDate: "July 15", 
                eventTiem: "11AM"
            },
        ui: {
           loading: true/false
        },
        errors: {
          login: ["Incorrect username/password combination"],
          signup: ["Username already taken"]
        },
        session: { 
           currentUserId: 1 
        }
    }
```