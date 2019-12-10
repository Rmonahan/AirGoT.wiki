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
         * SearchComponent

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
        * SearchComponent
        * MapComponent
        * `SpotIndexItem`

  * /spots/new
     * `SpotForm`

  * /spots/:spotId
     * `SpotShow`
       * `ReviewsIndex`
          * `ReviewsIndexItem`
       * `MapComponent`

  * /spots/:spotId/edit
      * `SpotForm`

  * /bookings/:bookingsId
     * `BookingShow`


