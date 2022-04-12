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
    channels: [{}, {}, {}, ...],
    email: "",
    first_name: "",
    id: Number,
    image_url: "",
    last_name: "",
    messages: [{}, {}, {}, ...]
}
```
## Businesses
```
--> state.channels
channels: {
    id: {},
    id: {},
    ...,
}

--> state.channels[id]
channels[id] = {
    description: "",
    id: Number,
    is_dm: Boolean,
    messages: [{}, {}, {}, ...]
    owner_id: Number,
    time_created: "",
    time_updated: "",
    title: "",
    users_ids: [],
    users_in_channel: [{}, {}, {}, ...]
}

--> state.channels[id].messages //to map over in react
all_messages = [
    {
        user_id: Number,
        channel_id: Number,
        content: Text
    },
    ...
]

--> state.channels[id].users_in_channel
messages = [
    {
        email: "",
        first_name: "",
        id: Number,
        image_url: "",
        last_name: ""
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