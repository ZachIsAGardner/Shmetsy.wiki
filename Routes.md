# HTML
* GET /StaticPagesController#root

# API Endpoints
## Users
  * POST /api/users - sign up

## Session
  * POST /api/session - log in
  * DELETE /api/session - log out

## Shops
  * GET /api/shops - returns shop information for the shops search feature
  * POST /api/shops - create a shop

## Listings
  * GET /api/listings/:id - returns listing for the listings search feature
  * POST /api/listings - creates a listing
  * PATCH /api/listings/:id - edit a listing
  * DELETE /api/listings/:id - remove a listing

## Cart
  * GET /api/users/carts/:id - returns cart

# Frontend Routes
* / - recommended listings, homepage
* /login - create a new session
* /signup - create a new user
* /shops/new - create a shop
* /shops/:shopId - shop profile
* /listings/new - create a listing
* /listings/:listingId - show a listing
* /listings/:listingId/edit - update a listing
* /users/carts/:cartId/new - add item to a cart
* /users/carts/:cartId/remove - remove item from a cart