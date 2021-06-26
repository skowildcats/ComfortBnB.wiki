```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "joe",
      },
      2: {
        id: 2,
        username: "bob",
      },
    },
    properties: {
      1: {
        id: 1,
        location: "Chicago",
        description: "High rise apartment",   
      },
      2: {
        id: 2,        
        location: "San Francisco",
        description: "One bedroom condo", 
      }
    },
   reservations: {
    1: {
        id: 2,
        stayLength: 5,
        occupants: 5,   
      },
    1: {
        id: 2,
        stayLength: 2,
        occupants: 2,  
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false,
    successfulReservation: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signUpForm: ["Password does not match", "Invalid password"],
    reservationForm: ["This property isn't available on the selected dates"],
  },
  session: { currentUserId: 2 }
}
```