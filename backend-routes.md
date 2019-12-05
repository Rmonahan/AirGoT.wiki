# Backend Routes

## HTML
  * GET / StaticPagesController#root


## API Endpoints

## users
  * GET /api/users/:id - returns the user for bookings and spots
  * POST /api/users - signs up a user

## session
  * POST /api/session - log in 
  * DELETE /api/session - log out

## spot
  * GET /api/spots - returns spots that match the search criteria
  * GET /api/spots/:id - returns the spot that matches the id
  * POST /api/spots - creates a spot to be listed
  * PATCH /api/spots/:id - edits a spot
  * DELETE /api/spots/:id - removes a spot


  

