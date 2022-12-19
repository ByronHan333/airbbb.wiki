```javascript 
{
  entities: {
    listings: {
      1: {
        id: 1,
        lat: 40.726,
        long: -73.991,
        hostId: 1,
        listingType: "Entire Place",
        title: "Holiday Choice",
        description: "Best Apartment in North Semisphere",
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
        hostId: 2,
        listingType: "Entire Place",
        title: "AirBnB award 2021",
        description: "Bookmark this place",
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
        firstName: "Ziyuan",
        lastName: "Han",
        email: "ziyuan.han@gmail.com",
        imgUrl: "airbbb.com/user/photos/1"       
      },
      2: {
        id: 2,
        firstName: "Steve",
        lastName: "Jobs",
        email: "steve.jobs@gmail.com",
        imgUrl: "airbbb.com/user/photos/2"
      }
    },
    reservations: {
        1: {
           id: 1, 
           userId: 2,
           listingId: 1,
           checkinDate: 2022-12-22,
           checkoutDate: 2022-12-31,
           numGuests: 3,
           price: 1000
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
    userId: 1
 }
} 
```