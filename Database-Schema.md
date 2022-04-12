## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| first_name     | varchar   | not null              |
| last_name      | varchar   | not null              |
| email          | varchar   | not null, unique      |
| phone          | integer   | not null, unique      |
| hashedPassword | varchar   | not null              |
| business_owner | boolean   | not null              |
| image_Url      | varchar   |                       |

## Businesses
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| owner_id       | integer   | not null, references User (user.id)|
| name           | varchar   | not null, primary key |
| description    | text      | not null              |
| phone          | int       | not null              |
| address        | varchar   | not null              |
| capacity       | int       | not null              |
| website        | varchar   |                       |


## Bookings
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| business_id    | integer   | not null, references Business (business.id)|
| service_id     | integer   | not null, references Service (service.id)|
| date_time      | datetime  | not null              |

## Languages
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| name           | varchar   | not null              |

## Business_Languages (join table)
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| business_id    | integer   | not null, references Business (business.id)|
| language_id    | integer   | not null, references Language (language.id)|


## Services
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| name           | varchar   | not null              |
| price          | integer   | not null              |

## Business_Services (join table)
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| business_id    | integer   | not null, references Business (business.id)|
| service_id     | integer   | not null, references Service (service.id)|

## Images
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| img_url        | varchar   | not null              |
| service_id     | integer   | references Service (service.id)|
| business_id    | integer   | references Business (business.id)|
| review_id      | integer   | references Review (review.id)|
| name           | varchar   |                       |
| description    | text      |                       |



## Favorites
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| business_id    | integer   | references Business (business.id) |
| user_id        | integer   | references User (user.id)|

## Reviews
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, references User (user.id)|
| business_id    | integer   | not null, references Business (business.id)|
| rating         | integer   | not null              |
| review         | text      | not null              |
| img_url        | integer   |                       |


***
## Database Diagram
<img width="816" alt="Screen Shot 2022-04-12 at 10 42 26 AM" src="https://user-images.githubusercontent.com/89670029/163022260-9f0f2045-e7e5-4f6c-ae27-8323a4eb08cc.png">



