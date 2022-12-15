```javascript 
{
  entities: {
    listings: {
      1: {
        id: 1,
        lat: 40.726,
        long: -73.991,
        ownerId: 1,
        listingType: "Entire Place",
        numRooms: 2,
        numBeds: 3,
        numBaths: 1,
        propType: "Apartment",
        hasHotTub: true/false,
        hasPool: true/false,
        hasWifi: true/false,
        hasParking: true/false,
        hasAC: true/false
      },
      2: {
        id: 2,
        lat: 40.722,
        long: -73.55,
        ownerId: 2,
        listingType: "Entire Place",
        numRooms: 4,
        numBeds: 6,
        numBaths: 3,
        propType: "House",
        hasHotTub: true/false,
        hasPool: true/false,
        hasWifi: true/false,
        hasParking: true/false,
        hasAC: true/false
      }
    },
    users: {
      1: {
        id: 1,
        firstName: "Phoebe",
        lastName: "Buffay",
        email: "Phoebbe@gmail.com",
        imgUrl: "cozybnb.com/user/photos/1"       
      },
      2: {
        id: 2,
        firstName: "Leon",
        lastName: "Lardo",
        email: "Decaprio19@gmail.com",
        imgUrl: "cozybnb.com/user/photos/2"
      }
    },
    reservations: {
        1: {
           id: 1, 
           userId: 2,
           listingId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    searchForm: ["Please complete all selections"],
  },
  session: { 
    userId: 2
 }
} 
```