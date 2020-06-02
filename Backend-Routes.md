## HTML
* Get / StaticPagesController#root

## API Endpoints

## **Users**
* GET /api/users- fetches a given user (i.e. host used later)
* POST /api/users - used during the signup/ login process

## **Session**
* POST /api/session - Logging in
* DELETE api/session - Logging out

## **Listings**
* GET /api/listings - Fetching all listings to display on the index page.
* GET /api/listing/:id - Fetching a single listing for a show page.


## **Bookings**
* GET /api/booking/:id - Fetching a single booking to display to a user.
* POST /api/booking - Used for creating a new booking
* DELETE /api/booking - Used to delete a booking within a given time frame


## **Reviews**
* GET /api/reviews - Fetching all reviews for a listing's show page.
* POST /api/review - Creating a new review for a booking.

### Extra notes on routes
* There will not need to be any additional routes for listings, as
 there will not be a host side to add and update/ delete listings.
* Bookings are private, so without host functionality, only the client will ever need to see their booking.
* All reviews will be available for display on a given listing's show page, but do not need to be deleted.
* Airbnb does not allow for changing reviews unless offensive, or inaccurate, therefore edit is not needed.
