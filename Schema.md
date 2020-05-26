## Users
<table style="width:100%">
    <tr>
        <th>Users</th>
        <th>Data Type</th>
        <th>Key: P/F</th>
        <th>Constraint</th>
        <th>Indexed?</th>
        <th>Associations</th>        
    </tr>
    <tr>
        <td>id</td>
        <td>integer</td>
        <td>P</td>
        <td>Null: False</td>
        <td></td>
        <td>`has_many :reviews`, `has_many :bookings` </td>
    </tr>
    <tr>
        <td>username</td>
        <td>string</td>
        <td></td>
        <td>Null: false</td>
        <td>Yes</td>
        <td></td>
    </tr>
    <tr>
        <td>email</td>
        <td>string</td>
        <td></td>
        <td>Null: false</td>
        <td>Yes</td>
        <td></td>
    </tr>
    <tr>
        <td>password_digest</td>
        <td>string</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>session_token</td>
        <td>string</td>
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
        <th>Data Type</th>
        <th>Key: P/F</th>
        <th>Constraint</th>
        <th>Indexed?</th>
        <th>Associations</th>
    </tr>
    <tr>
        <td>house_id</td>
        <td>integer</td>
        <td>P</td>
        <td>Null: false</td>
        <td></td>
        <td>Has many Reviews</td>
    </tr>
    <tr>
        <td>name</td>
        <td>string</td>
        <td></td>
        <td>Null: false</td>
        <td>Yes</td>
        <td></td>
    </tr>
    <tr>
        <td>user_id</td>
        <td>integer</td>
        <td>F</td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>latitude</td>
        <td>string</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>longitude</td>
        <td>string</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>size </td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>bedrooms</td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>bathrooms</td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>pricing</td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
     </tr>
     <tr>
        <td>description</td>
        <td>text</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>max_num_guests</td>
        <td>integer</td>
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
        <th>Data Type</th>
        <th>Key: P/F</th>
        <th>Constraint</th>
        <th>Indexed?</th>
        <th>Associations</th>
    </tr>
    <tr>
        <td>id</td>
        <td>integer</td>
        <td>P</td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>house_id</td>
        <td>integer</td>
        <td>F</td>
        <td>Null: false</td>
        <td></td>
        <td>`belongs_to :listing`, `belongs_to :guest`</td>
    </tr>
    <tr>
        <td>listing_id</td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>guest_id</td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>num_guest</td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>start_date</td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>end_date</td>
        <td>integer</td>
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
        <th>Data Type</th>
        <th>Key: P/F</th>
        <th>Constraint</th>
        <th>Indexed?</th>
        <th>Associations</th>
    </tr>
    <tr>
        <td>id</td>
        <td>integer</td>
        <td>P</td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>booking_id</td>
        <td>integer</td>
        <td>F</td>
        <td>Null: false</td>
        <td></td>
        <td>`belongs_to :booking`</td>
    </tr>
    <tr>
        <td>title</td>
        <td>string</td>
        <td></td>
        <td>Null: false</td>
        <td>Yes</td>
        <td></td>
    </tr>
    <tr>
        <td>body</td>
        <td>text</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>rating</td>
        <td>integer</td>
        <td></td>
        <td>Null: false</td>
        <td></td>
        <td></td>
    </tr>

</table>