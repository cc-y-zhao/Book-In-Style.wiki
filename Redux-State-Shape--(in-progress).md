## State (Overview)
```
state: {
    session: {},
    businesses: {},
    listings: {},
    bookings_customer: {},
    bookings_business: {},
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
search: {
    search_input: "",
    users_results: [{}, {}, {}, ...]
}

--> state.search.users_reults
users_results: [
    {
        channels: [{}, {}, {}, ...]
        email: "",
        first_name: "",
        id: Number,
        image_url: "",
        last_name: ""
        messages: [{}, {}, {}, ...]
    }
]

--> state.search.messages
// for future implementation of search for messages

--> state.search.channels
// for future implementation of search for channels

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