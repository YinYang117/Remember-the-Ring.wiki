# Database Schema
## users
| column name    | data type     | details     |
|----------------|---------------|-------------|
| id            | integer      | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| hashed_password | string.binary | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null|

## Spots
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| user_id | integer | not null |
| universe | string | not null |
| world | string | not null |
| description | string | |
| price | string | |