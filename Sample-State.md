# Sample State 

```js
{
  entities: {
    hostings: {
     1: {
        id: 1,
        guestId: 12,
        hostId: 2,
        cityId: 4,
        long: 2.344,
        lat: -79.3939,
        img: www.img.com,
        rating: 2.3,
        ratingCounts: 23,
        description: 'Very cozy and delightful Pillow!',
     
      },
    },
    host: {
      11: {
        id: 11,
        username: "Give_Me_MYPillow123",
        hostingsId: [1,3],
        fname: 'Jenny',
        lname: 'Isthatyou',
        about: 'I voted for no one',
        sex: M,
        age: 14,
        
      },
    },
    guest: {
        25: {
        id: 25,
        username: "LovePillow!",
        hostingsId: [4],
        fname: 'Forest',
        lname: 'Gumppy',
        about: 'I voted everyone',
        sex: F,
        age: 44,

      }
    },
    booking: {

     14: {
        id: 14,
        hostingId: 1,
        guestId: 25,
        startDate: Nov 13 2004
        endDate: Nov 15 2004,
        status: approved,
      }
    }

    necessities: {
     17: {
        id: 17,
        hostingId: 1,
        wifi: true,
        shower: true,
        bathroom: true,
        blanket: true,
        tv: true,
        electricity: true,
        laundry: true,
        maxGuest: true,
        kitchen: true,
      }
    }




  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    hostingsForm: ["Hostings about cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```