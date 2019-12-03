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
| house_type | string | not null|
| max_occupants | integer | not null|
| price | integer | not null|
| number_of_bedrooms | integer | not null|
| number_of_beds | integer | not null|
| number_of_bathrooms| integer | not null|
|accessibly_rooms| string |
| square_foot | integer | not null|
| full_house | boolean | not null |
| designated_for_guests | boolean | not null|
| additional_amenities | string | 
|created_at | datetime| not null |
|updated_at | datetime| not null |

