    {
      entities: {
         users: {
          1: {
            id: 1,
            username: JohnSnow, 
            first_name: John,
            last_name: Snow,
            booking_ids: [33],
            review_ids: []
          },
          2: {
            id: 2,
            username: NedStark,
            first_name: Ned,
            last_name: Stark,
            booking_ids: [44],
            review_ids: []
          },
          3: {
            id: 3,
            username: JamieLannister,
            first_name: Jamie,
            last_name: Lannister,
            booking_ids: [],
            review_ids: [57,67]
          }
        },
        spots: {
          10: {
            id: 10,
            booking_ids: [33],
            review_ids: [57],
            lat: 54.334521,
            long: 120.22304,
            address: 48  Eastern Road,
            zipcode: 43210,
            title: Great house,
            allegiance: House Stark,
            danger_rating: 3,
            photos: house.jpg,
            available_dates: 1/2/2020 - 1/10/2020
            house_type: condo
            max_occupants: 5
            price: 144
            number_of_bedrooms: 4
            number_of_beds: 5,
            number_of_bathrooms: 2,
          },
          22: {
            id: 22,
            booking_ids: [44],
            review_ids: [67],
            lat: 70.334521,
            long: -100.22304,
            address: 20 Kings Road,
            zipcode: 21540,
            title: Best house ever,
            allegiance: House Lannister,
            danger_rating: 1,
            photos: couch.jpg,
            available_dates: 2/10/2020 - 2/15/2020, 3/5/2020 - 3/08/2020,
            house_type: mansion,
            max_occupants: 15,
            price: 800,
            number_of_bedrooms: 12,
            number_of_beds: 15,
            number_of_bathrooms: 8,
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
          file_path_name: /couch.jpg,
          spot_id: 10
        },
        210: {
          file_path_name: /castle.jpg,
          spot_id: 10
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