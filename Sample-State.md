Upon first logging in. Default state:
```javascript
    entities: {
        users: {
            1: { 
                id: 1,
                username: "Nicholas Halloran",
                passwordDigest: [FILTERED],
                sessionToken: adlfaskdjfal;skdfj3207rasgka24989fh,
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
                eventIds: [3, 4]
                localPlaces: ["Golden Gate Park", "Marin Headlands", "Presidio"] 
                hostIds: [2]
            }
        }
        events: {
            2: {
                id: 3,
                name: "Hike up Mount Tam", 
                date: "June 18",
                time: "7AM"
            },
            3: {
                id: 4, 
                name: "Picnic in Dolores Park",
                date: "July 15", 
                time: "11AM"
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