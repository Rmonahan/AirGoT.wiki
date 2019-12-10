    {
      entities: {
         users: {
          1: {
            id: 1,
            email: JohnSnow@starks.com, 
            firstName: John,
            lastName: Snow,
            bookingIds: [33],
            reviewIds: []
          },
          2: {
            id: 2,
            email: NedStark@starks.com,
            firstName: Ned,
            lastName: Stark,
            bookingIds: [44],
            reviewIds: []
          },
          3: {
            id: 3,
            email: JamieLannister@lannisters.com,
            firstName: Jamie,
            lastName: Lannister,
            bookingIds: [],
            reviewIds: [57,67]
          }
        },
        spots: {
          10: {
            id: 10,
            bookingIds: [33],
            reviewIds: [57],
            lat: 54.334521,
            long: 120.22304,
            address: 48  Eastern Road,
            zipcode: 43210,
            title: Great house,
            allegiance: House Stark,
            danger_rating: 3,
            photos: house.jpg,
            availableDates: 1/2/2020 - 1/10/2020
            house_type: condo
            max_occupants: 5
            price: 144
            numberOfBedrooms: 4
            numberOfBeds: 5,
            numberOfBathrooms: 2,
          },
          22: {
            id: 22,
            bookingIds: [44],
            reviewIds: [67],
            lat: 70.334521,
            long: -100.22304,
            address: 20 Kings Road,
            zipcode: 21540,
            title: Best house ever,
            allegiance: House Lannister,
            danger_rating: 1,
            photos: couch.jpg,
            availableDates: 2/10/2020 - 2/15/2020, 3/5/2020 - 3/08/2020,
            houseType: mansion,
            maxOccupants: 15,
            price: 800,
            numberOfBedrooms: 12,
            numberOfBeds: 15,
            numberOfBathrooms: 8,
           }
        },
        bookings: {
          33: {
            id: 33,
            userId: 1,
            spotId: 10,
            startDate: 1/2/2020
            endDate: 1/4/2020
            price: 144
          },
          44: {
            id: 44,
            userId: 2,
            spotId: 22,
            startDate: 2/10/2020,
            endDate: 2/15/2020,
            price: 800
          }
       },
       photos: {
        102: {
          imagePath: /couch.jpg,
          spotId: 10
        },
        210: {
          imagePath: /castle.jpg,
          spotId: 10
        },
       reviews: {
        57: {
          id: 57,
          userID: 3,
          spotID: 10,
          title: Great place to stay!,
          description: Had a great time here and host was great!,
          rating: 5
        },
        67: {
          id: 67,
          userID: 3,
          spotID: 22,
          title: Overpriced "mansion"!,
          description: Called a mansion and the place is definitely big but no upkeep at all. Some of the rooms 
 had no power!,
          rating: 2
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
      },
      session: { currentUserId: 3 }
    }