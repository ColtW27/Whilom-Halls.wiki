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
  * login (optional)
  * signup (optional)

* /search
  * SearchIndex
    * GoogleMapIndex
* /listing
  * ListingIndex
    * GoogleMapShow
* /listing/:listingId
  * ListingShow
    * ReviewIndex
    * GoogleMapShow
    * BookingForm
* /booking/:bookingId
 
