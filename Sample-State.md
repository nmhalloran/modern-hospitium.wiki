Upon first logging in. Default state:
```javascript
    entities: {
        users: {
            1: { 
                id: 1,
                username: "Nicholas Halloran",
                imgUrl: <this_great_pic>,
                homeLocationId: [617], //Boston, not in sample state 
                currentLocationId: [415],
                hasCouch: no,
                visitedLocationIds: [415],
                scheduledTrips:[] 
                reviewIds: [1]
            }
            2: {
                id: 2, 
                username: "Nate Cunha", 
                imgUrl: <this_great_pic>,
                homeLocationId: [508], //MANCHESTER, NH, not in sample DATABASE 
                currentLocationId: [415], 
                hasCouch: yes, 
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
                name: "San Francisco", 
                imgUrl: <this_great_pic>,
                eventIds: [3, 4]
                localPlaces: ["Golden Gate Park", "Marin Headlands", "Presidio"] 
                hostIds: [2]
            }
        }
        events: {
            3: {
                id: 3,
                name: "Hike up Mount Tam", 
                imgUrl: <this_great_pic>,
                date: "June 18",
                time: "7AM",
                locationId: 415, 
                confirmedAttendeeIds: [1, 2]
            },
            4: {
                id: 4, 
                name: "Picnic in Dolores Park",
                imgUrl: <this_great_pic>,
                date: "July 15", 
                time: "11AM",
                locationId: 415,  
                confirmedAttendeeIds: [1, 2]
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