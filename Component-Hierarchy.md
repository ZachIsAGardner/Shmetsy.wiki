## Functional Component Hierarchy
* Root
  * App
    * Header
    * MainPage
    * Footer

## Header
  * Components:
    * Search
    * Session
    * Cart

## Listings
  * ListingIndexContainer + ListingIndex
    * Route: /#/listings
    * State: listings

  * ProfileIndexContainer + ListingIndex
    * Route: /#/users/:userId
    * State: listings, users
    * Components:
      * ListingsIndexItem
        * State listings[:id], users[:id], ui

  * ListingShowContainer + ListingShow
    * Route: /#/listings/:listingId
    * State: listings[:id], users[:id], ui

  * ListingFormContainer + ListingForm
    * Route: /#/listings/new
    * State: errors.listingForm

## Cart
  * Route: /#/users/:userId/cart
  * State: items
  * Components:
    * ListingsIndexItem
      * State: listings[id]

## Session
  * SessionFormContainer + SessionForm
    * Route: /#/login & /#/signup
    * state: errors.login

## ListingsSearch
  * ListingSearchIndexContainer + ListingSearchIndex
    * Route: /#/
    * State: ui
    * Components:
      * ListingSearchIndexItem



