#### Component Organization

***

* Root
    * App
      * Navigation bar/ header
      * Main page content
      * Footer
#### All of the below are rendered in the main content section.

* /
  * Main page
  * RandomIndex 
*
* /login
  * SessionForm (modal)
* /signup
  * SignupForm (modal)

* /search
  * SearchIndex
    * GoogleMapIndex
* /listing
  * ListingIndex
    * GoogleMapShow
* /listing/:listingId
  * ListingShow
    * ReviewIndex
* /booking/:bookingId
  * BookingForm
