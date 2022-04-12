## State (Overview)
```
state: {
    session: {},
    businesses: {},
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
    id: {},
    id: {},
    ...,
}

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

--> state.businesses[id].bookings //to map over in react
bookings = [
    {
        user_id: Number,
        channel_id: Number,
        content: Text
    },
    ...
]

```
## Bookings
```
--> state.search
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