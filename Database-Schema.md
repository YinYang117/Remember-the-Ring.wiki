# Database Schema
## users
| column name    | data type     | details     |
|----------------|---------------|-------------|
| id            | integer      | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, unique |
| hashed_password | string.binary | not null |
| current_level | integer | not null |
| current_exp | integer | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null|

## tasks
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| title | string | not null |
| description | string | |
| experience_reward | integer | not null |
| completed | boolean | not null |
| list_id | integer | not null |
| user_id | integer | not null |
| due_date | string | |
| due_time | string | |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* list_id references lists table
* user_id references users table

## lists
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| title | string | not null |
| user_id | integer | not null |
| category_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references users table
* category_id references categories table

## categories
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| name | string | not null |
| user_id | integer | not null |

* user_id references users table  