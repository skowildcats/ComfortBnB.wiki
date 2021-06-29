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
        longitude: 41.85,
        latitude: -87.65,
        description: "High rise apartment",   
      },
      2: {
        id: 2,        
        longitude: 37.77,
        latitude: 122.41,
        description: "One bedroom condo", 
      }
    },
   reservations: {
      1: {
        id: 2,
        checkinDate: 7/1/2021,
        checkoutDate: 7/10/2021,
        occupants: 5,   
        propertyId: 1,
      },
      2: {
        id: 2,
        checkinDate: 7/4/2021,
        checkoutDate: 7/6/2021,
        occupants: 2,  
        propertyId: 2
      },
      3: {
        id: 3,
        checkinDate: 7/12/2021,
        checkoutDate: 7/15/2021,
        occupants: 4,  
        propertyId: 1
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