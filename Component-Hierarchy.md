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
    * Components:
      * ListingsIndexItem
        * State listings[:id], shops[:id], ui

  * ShopShowContainer + ListingIndex
    * Route: /#/shops/:shopId
    * State: listings, shop
    * Components:
      * ListingsIndexItem
        * State listings[:id], shops[:id], ui

  * ListingShowContainer + ListingShow
    * Route: /#/listings/:listingId
    * State: listings[:id], shops[:id], ui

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



