## State (Overview)
```
state: {
    session: {},
    businesses: {},
    listings: {},
    bookings: {},
    reviews: {},
    favorites : {},
}
```
## Session
```
user: {
    id: "",
    email: "",
    first_name: "",
    last_name: "",
    phone: "",
    image_url: "",
}
```
## Businesses
```
--> state.businesses
businesses: {
    businesses_list: [{}, {}, {}, ...]
    id: {},
    id: {},
    ...,
}

--> state.businesses.businesses_list
businesses_list = [
    {}, 
    {}, 
    ...
]

--> state.businesses[id]
businesses[id] = {
    owner_id: "",
    name: "",
    description: "",
    phone: "",
    address: "",
    capacity: "",
    website: "",
    bookings: [{}, {}, {}, ...]
}

```
## Bookings
```
--> state.bookings
bookings: {
    bookings_list: [],
    bookings_by_business: {}
    id: {},
    id: {}, 
}

--> state.bookings.bookings_list
bookings_list: [
    {},
    {}, 
    ...
]

--> state.bookings.bookings_by_business
bookings_by_business: {
        business_id: { },
        business_id: { },
        business_id: { },
}

```
## Reviews
```
--> state.modals
modals: {
    currentModal: {}
    modalMount: {},
    searchModalMount: {},
    modalDisplay: Boolean,
    searchDisplay: Boolean
}
```
## Favorites
```
--> state.modals
modals: {
    currentModal: {}
    modalMount: {},
    searchModalMount: {},
    modalDisplay: Boolean,
    searchDisplay: Boolean
}
```