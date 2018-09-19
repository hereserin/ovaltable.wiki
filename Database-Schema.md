# Database Schema 

## `users`

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id`  | integer  | not null, primary key |
| `username` | string | not null |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null |  
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true` 
* index on `session_token, unique true`

## `restaurants`

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id`  | integer  | not null, primary key |
| `restaurant_name` | string | not null |
| `max_capacity` | integer | not null |
| `restaurant_description` | text | not null | 
| `dining_style_id` | integer | not null | 
| `phone_number` | string | not null | 
| `website_url` | string | not null | 
| `dress_code_id` | integer | not null | 
| `physical_address` | string | not null | 
| `region_key_id` | integer | not null |
| `image_thumbnail_url` | string | not null | 

* index on `restaurant_name` 
* index on `dining_style_id` 
* index on `dress_code_id` 
* index on `region_key__id`

## `region_key` 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null | 
| `region_key` | string | not null | 

## `dining_styles` 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null | 
| `dining_style` | string | not null | 

## `dress_codes` 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null | 
| `dress_code` | string | not null | 

## `reservations`

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null | 
| `restaurant_id` | integer | not null | 
| `user_id` | integer | not null | 
| `party_size` | integer | not null | 
| `date_and_time` | datetime | not null | 
| `time_block` | integer | not null |
| `duration` | integer | not null |
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 
 
* index on `restaurant_id`
* index on `user_id`
* index on `date_and_time` 

## `hours_of_operation` 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `day_of_week` | string | not null | 
| `time_block` | integer | not null | 


## Joins: Hours of Operation & Restaurants 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `hours_of_operation_id` | string | not null | 
| `restaurant_id` | integer | not null | 

## Joins: Hours of Operation & Reservations 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `hours_of_operation_id` | string | not null | 
| `reservation_id` | integer | not null | 

## `reviews`

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null | 
| `restaurant_id` | integer | not null | 
| `user_id` | integer | not null | 
| `dine_date` | datetime | not null | 
| `review_body` | text | not null | 
| `rating_overall` | integer | not null | 
| `rating_food` | integer | not null | 
| `rating_service` | integer | not null | 
| `rating_ambiance` | integer | not null | 
| `helpfulness_votes` | integer | not null | 
| `created_at` | datetime | not null | 

* index at `created_at`
* index at `helpfulness_votes` 
* index at `restaurant_id` 

## `photos`

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `photo_url` | string | not null | 
| `restaurant_id` | integer | not null | 
| `user_id` | integer | not null | 
| `caption` | string | not null | 


## `tags`

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `tag_title` | string | not null | 


## Joins: Tags & Restaurants

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `tag_id` | integer | not null | 
| `restaurant_id` | integer | not null | 

## `cuisines` 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `cuisine_name` | string | not null | 

## Joins: Cuisines & Restaurants 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `cuisine_id` | string | not null | 
| `restaurant_id` | integer | not null | 

*(note: a joins table exists so a restaurant can serve multiple cuisines) 

## `favorites` Joins: Users & Restaurants 

| Column Name  | Data Type | Details | 
| ------------ | --------- | ------- |
| `id` | integer | primary key, not null |
| `restaurant_id` | integer | not null | 
| `user_id` | integer | not null | 

(...maybe will add a table of available timeslots that will take from hours of op and reservations, so that info can be directly asked for and used...or deal with this using logic in a selector in frontend?)