```
{

    entities: {
        users: {
            44: {
                id: 44,
                first_name: 'Cynthia',
                last_name: 'Rhumes',
                email: 'CynthiaRhumes33',
                booking_ids: [2, 6],
            },

            35: {
                id: 35,
                first_name: 'Francis',
                last_name: 'Binns',
                email: 'FrancisBinns2',
                booking_ids: [3],
            },

            61: {
                id: 61,
                first_name: 'Karen',
                last_name: 'Scott',
                email: 'MaliciousMom9',
                booking_ids: [3],
            }
        },

        bookings: {
            2: {
                id: 2,
                listing_id: 11,
                guest_id: 44,
                num_guest: 2,
                start_date: '06-20-2020',
                end_date: '06-26-2020'
            },

            6: {
                id: 6,
                listing_id: 14,
                guest_id: 44,
                num_guest: 3,
                start_date: '09-01-2020',
                end_date: '09-13-2020'
            },

            3: {
                id: 3,
                listing_id: 18,
                guest_id: 35,
                num_guest: 6,
                start_date: '10-31-2020',
                end_date: '11-31-2035'
            }

        },

        listings: {
            11: {
                id: 11,
                name: 'Village Manor',
                latitude: '43.341160',
                longitude '-75.755219',
                size, 4600,
                bedrooms: 6,
                bathrooms: 4,
                pricing: 475,
                max_num_guests: 12,
            },

            18: {
                id: 18,
                name: 'Allerdale Hall',
                latitude: '53.724590',
                longitude '-1.866240',
                size, 8800,
                bedrooms: 14,
                bathrooms: 9,
                pricing: 666,
                max_num_guests: 35,

            },

            14: {
                id: 14,
                name: 'Wuthering Heights',
                latitude: '53.724590',
                longitude '-1.866240',
                size, 6735,
                bedrooms: 9,
                bathrooms: 5,
                pricing: 355,
                max_num_guests: 19,

            }

        },

        reviews: {
            63: {
                id: 63,
                booking_id: 2,
                title: 'Great Stay',
                body: 'I love this wonderful place on the water, great food/shopping!',
                rating: 5
            },

            72: {
                id: 72,
                booking_id: 6,
                title: 'High Ceilings and crown molding',
                body: "What more could you love? It's quite windy though...",
                rating: 5
            },

            76: {
                id: 76,
                booking_id: 3,
                title: "I never want to leave",
                body: "The water runs red at first, I'm glad I was only there a night... or was it two?",
                rating: 3
            }

        }
    },

    ui: {
        loading: true / false
        modalOpen: true / false
    },

    errors: {
        login: ["Incorrect username/password"],
        booking: ["You must select a valid start/end date"],
    },

    session: { currentUserId: 14 }
}
```