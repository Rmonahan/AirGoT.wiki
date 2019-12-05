# Database Schema 

### Users

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, index, unique|
| email | string | not null, unique|
| password_digest | string | not null |
|session_token |string |not null, unique |
|created_at | datetime| not null |
|updated_at | datetime| not null |

### Spots

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| owner_id | integer | not null, index, foreign key|
| address | string | not null|
| city | string | not null|
| state | string | not null|
| zip_code| integer| not null|
|title| string| not null |
|description | string | not null|
|photos| string |
|available_dates| string|
|allegiance| string | not null
|danger rating| integer | not null
| house_type | string | not null|
| max_occupants | integer | not null|
| price | integer | not null|
| number_of_bedrooms | integer | not null|
| number_of_beds | integer | not null|
| number_of_bathrooms| integer | not null|
| square_foot | integer | not null|
| full_house | boolean | not null |
| additional_amenity_ids | integer | 
|created_at | datetime| not null |
|updated_at | datetime| not null |

### Amenities

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | integer | not null  |
|created_at | datetime| not null |
|updated_at | datetime| not null |

### Bookings

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, index, foreign key |
| spot_id | integer | not null, index, foreign key |
| start_date | date | not null|
| end_date | date | not null|
| price | integer | not null|
|created_at | datetime| not null |
|updated_at | datetime| not null |

### Reviews

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, index, foreign key |
| spot_id | integer | not null, foreign key |
| host_id | integer | not null, index, foreign key |
| title | string |
| description | string | 
| rating | integer | not null|
|created_at | datetime| not null |
|updated_at | datetime| not null |



