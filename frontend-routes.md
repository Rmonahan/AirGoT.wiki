# Frontend Routes

Components
  * `Root`
    *  `App`
       * `NavBar`
       * `(main component goes here)`
       * `Footer`


Frontend Routes
  * /
     * `Homepage`
         * `SearchComponent`
         * `SpotsAroundTheWorldComponent`
             * `SpotsAroundTheWorldItem`
         * `TopSpotsComponent`

  * /login
     * `SessionForm`

  * /signup
     * `CreateUserForm`

  * /users/:userId
     * `ProfileComponent`
     * `BookingsIndex`
        * `BookingsIndexItem`

  * /spots
     * `SpotIndex`
        * `MapComponent`
        * `SpotIndexItem`

  * /spots/new
     * `SpotForm`

  * /spots/:spotId
     * `SpotShow`
       * 'PhotosIndex'
          * 'PhotosItem'
       * BookingForm
       * 'SpotDescriptionIndex'
          * DescriptionComponent
              * AmenitiesIndex
                  * AmenitiesItem
          * 'CalendarComponent'
       * `ReviewsIndex`
          * `ReviewsIndexItem`
       * `MapComponent`

  * /spots/:spotId/edit
      * `SpotForm`

  * /bookings/:bookingsId
     * `BookingShow`


