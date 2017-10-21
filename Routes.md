HTML
* GET /StaticPagesController#root

API Endpoints
* Users
  * POST /api/users - sign up

* Session
  * POST /api/session - log in
  * DELETE /api/session - log out

* Shops
  * GET /api/shops - returns shop information for the shop search feature
  * POST /api/shops - create a shop

* Listings
  * GET /api/listings/:id - returns listing
  * POST /api/listings - creates a listing
  * PATCH /api/listings/:id - edit a listing
  * DELETE /api/listings/:id - remove a listing

* Cart
  * GET /api/carts/:id - returns cart
  * PATCH /api/carts - add item to cart
  * DELETE /api/carts - remove item from cart

Frontend Routes
* /login - create a new session
* /signup - create a new user
* /main - random/ recommended listings, homepage
* /shops/new - create a shop
* /shops/:shopId - shop profile
* /listings/new - create a listing
* /listings/:listingId - show a listing
* /listings/:listingId/edit - update a listing
* /cart/:cartId/ - add item to a cart
* /cart/:cartId/ - remove item from a cart