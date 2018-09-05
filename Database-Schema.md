``(Database Schema here)

## Users

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| id  | integer  | not null, primary key |
| username | string | not null |
| password_digest | string | not null |
| session_token | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username
* index on session_token 

## Restaurants

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| id  | integer  | not null, primary key |
| restaurant_name | string | not null |
| dining_style | string | not null | 
| phone_number | string | not null | 
| website_url | string | not null | 
| dress_code | string | not null | 
| executive_chef | string | not null | 
| physical_address | string | not null | 
| parking_details | text | n/a |
| menu_standard | text | n/a | 
| menu_breakfast | text | n/a | 
| menu_brunch | text | n/a | 
| menu_lunch | text | n/a | 
| menu_dinner | text | n/a | 

* index on restaurant_name 





Users
| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |