Upon first logging in. Default state:

    entities: {
        users: {
            1: { <br/>
            id: 1,<br/>
            username: "Nicholas Halloran",<br/>
            home_location: "Boston", <br/>
            current_location: "San Francisco",<br/>
            has_couch: no,<br/>
            visited_locations: ["San Francisco", "Bratislava", "Prague", "Paris", "Istanbul"],<br/>
            scheduled_trips:[] <br/>
            reviewIds: [1]<br/>
            }
      2: {<br/>
        id: 2, <br/>
        username: "Nate Cunha", <br/>
        home_location: "Manchester", <br/>
        current_location: "San Francisco", <br/>
        has_couch: yes, <br/>
        visitedLocations: ["Seattle", "Miami", "San Francisco", "Boston"],<br/>
        scheduledTrips: [],<br/>
        reviewIds: [1]<br/>
    }
    reviews: {<br/>
        1: {<br/>
            id: 1, <br/>
            reviewBody: "Nate is the best!", <br/>
            positive: YES ,<br/>
            hostID: 2, <br/>
            visitorID: 1<br/>
        },<br/>
        
    location: {<br/>
        id: 415, <br/>
        locatioName: "San Francisco", <br/>
        eventIds: [3, 4]<br/>
        localPlaces: ["Golden Gate Park", "Marin Headlands", "Presidio"] <br/>
        hostIds: [2]<br/>
    }
    events: {<br/>
        2: {<br/>
            id: 3, <br/>
            eventName: "Hike up Mount Tam", <br/>
            eventDate: "June 18", <br/>
            eventTime: "7AM"<br/>
        },
        3: {<br/>
            id: 4, <br/>
            eventName: "Picnic in Dolores Park", <br/>
            EventDate: "July 15", <br/>
            eventTiem: "11AM"<br/>
        } ,
    ui: {<br/>
    loading: true/false<br/>
    },<br/>
    errors: {<br/>
      login: ["Incorrect username/password combination"],<br/>
      signup: ["Username already taken"]<br/>
    },
    session: { <br/>
       currentUserId: 1 <br/>
    }<br/>
}
