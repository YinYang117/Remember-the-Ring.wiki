# Database Schema
## Users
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
| createdAt | timestamp | |
| updatedAt | timestamp | |

## Bookings
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| user_id | integer | not null |
| spot_id | integer | not null |
| startDate | datetime | not null |
| endDate | datetime | not null |
| createdAt | timestamp | |
| updatedAt | timestamp | |

## Images
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| user_id | integer | not null |
| url | string | |
| createdAt | timestamp | |
| updatedAt | timestamp | |

## Reviews
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| user_id | integer | not null |
| spot_id | integer | not null |
| review | string | not null |
| createdAt | timestamp | |
| updatedAt | timestamp | |
