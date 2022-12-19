```javascript 
{
  entities: {
    listings: {
      1: {
        id: 1,
        title: "Holiday Choice",
        description: "Best Apartment in North Semisphere",
        hostId: 1,
        address: "180 Geary st. San Francisco, CA 94115",
        lat: 40.726,
        long: -73.991,
        price: 100,
        numBeds: 3,
        hasWifi: true,
        hasAC: true
      },
      2: {
        id: 2,
        title: "AirBbB award 2021",
        description: "Bookmark this place now!",
        hostId: 2,
        address: "180 Geary st. San Francisco, CA 94115",
        lat: 40.726,
        long: -73.991,
        price: 200,
        numBeds: 3,
        hasWifi: true,
        hasAC: true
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