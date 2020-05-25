## Users
<table style="width:100%">
    <tr>
        <th>Users</th>
        <th>Key: P/F</th>
        <th>Constraint</th>
        <th>Indexed?</th>
        <th>Associations</th>        
    </tr>
    <tr>
        <td>User_id</td>
        <td>P</td>
        <td>Null: False</td>
        <td></td>
        <td>Has many reviews, Has many bookings, has one rating(avg) </td>
    </tr>
    <tr>
        <td>Username</td>
        <td></td>
        <td>Null: false</td>
        <td>Yes</td>
        <td></td>
    </tr>
    <tr>
        <td>Email</td>
        <td></td>
        <td>Null: false</td>
        <td>Yes</td>
        <td></td>
    </tr>
    <tr>
        <td>Password Digest</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Session Token</td>
        <td></td>
        <td>Null: false, unique: true </td>
        <td>Yes</td>
        <td></td>
    </tr>
</table>


## Listings
<table style="width:100%">
    <tr>
        <th>Listings</th>
        <th>Key: P/F</th>
        <th>Constraint</th>
        <th>Indexed?</th>
        <th>Associations</th>
    </tr>
    <tr>
        <td>House Id</td>
        <td>P</td>
        <td>Null: false</td>
        <td></td>
        <td>Has many Reviews</td>
    </tr>
    <tr>
        <td>Name</td>
        <td></td>
        <td>Null: false</td>
        <td>Yes</td>
        <td></td>
    </tr>
    <tr>
        <td>User Id</td>
        <td>F</td>
        <td>Null: false</td>
        <td></td>
        <td>Belongs to user(guest)</td>
    </tr>
    <tr>
        <td>Address</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Size(sql ft) </td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Bedrooms</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Bathrooms</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
   <tr>
        <td>Pricing</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
     <tr>
        <td>Photographs</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
     <tr>
        <td>Description</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Amenities</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Max Num Guests</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Availability </td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Average Rating </td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
</table>


## Bookings
<table style="width:100%">
    <tr>
        <th>Bookings</th>
        <th>Key: P/F</th>
        <th>Constraint</th>
        <th>Indexed?</th>
        <th>Associations</th>
    </tr>
    <tr>
        <td>Booking_id</td>
        <td>P</td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>House_id</td>
        <td>F</td>
        <td>Null: false</td>
        <td></td>
        <td>Belongs_to Listing, Belongs_to_user(guest)</td>
    </tr>
    <tr>
        <td>Num guest</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Length of Stay</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>

</table>

## Reviews 
<table style="width:100%">
    <tr>
        <th>Reviews</th>
        <th>Key: P/F</th>
        <th>Constraint</th>
        <th>Indexed?</th>
        <th>Associations</th>
    </tr>
    <tr>
        <td>Review Id</td>
        <td>P</td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>House_id</td>
        <td>F</td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Guest Id</td>
        <td>F</td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Title</td>
        <td></td>
        <td>Null: false</td>
        <td>Yes</td>
        <td></td>
    </tr>
    <tr>
        <td>Body</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Rating</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>

</table>