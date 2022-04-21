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
--> state.reviews
reviews: {
    reviews_by_business: {},
    reviews_by_user: {}
}

--> state.reviews.reviews_by_business
reviews_by_business: {
    business_id: {},
    business_id: {}
}

--> state.reviews.reviews_by_business.business_id 
business_id: {
    review_id: {},
    review_id: {}
}

--> state.reviews.reviews_by_user
reviews_by_user: {
    user_id: {},
    user_id: {}
}
```
## Favorites
```
--> state.favorites
favorites: {
    user: {},
    business: {},
}

--> state.favorites.user
user: {
    user_id: {
        business_id: {business_name, business_cover_photo},
        business_id: {business_name, business_cover_photo},
        favorites_list: []
    }
}

--> state.favorites.business
business: {
    business_id: {
        user_id: { favorite },
        user_id: { favorite },
    }
}
```