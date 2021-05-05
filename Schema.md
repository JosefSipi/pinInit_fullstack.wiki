# # `users`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `email` | string | not null, unique |
| `f_name` | string | not null |
| `l_name` | string |  |
| `username` | string | not null, unique (>2 && <21 ) |
| `bio` | text |  |
| `age` | integer | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `boards`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `owner_id` | integer | not null, indexed, foreign key|
| `title` | string | not null, unique |
| `description` | text | |
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

## `pins`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `pin_type` | text | not null |
| `ori_added_by_id` | integer | indexed |
| `title` | string | not null |
| `description` | text | limit: 500 |
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* `ori_added_by_id` user id of the user who originally pinned it
* `pin_type` this will either be "repined" or "original"

## `boards_pins_joins`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `pin_id` | integer | not null, indexed|
| `board_id` | integer | not null, indexed|


## `likes`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `liker_id` | integer | not null, indexed, foreign key |
| `likeable_id` | integer | not_null, indexed, foreign key|
| `likeable_type` | string | not_null, indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* `likeable_id` this will be the id of a comment or pin
* `likeable_type` this will be "comment" or "pin"

## `comments`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `commenter_id` | integer | not null, indexed, foreign key |
| `body` | text | not null, limit: 500 |
| `pin_id` | integer | not null, indexed, foreign key |
| `parent_comment_id` | integer | indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* `pin_id` the id of the pin on which the comment was made
* `parent_comment_id` this will be the id of a parent comment or null if it doesn't exist

## `follows`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `follower_id` | integer | not null, indexed, foreign key |
| `followee_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

# Bonuses

## `profiler`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `user_id` | integer | not null, indexed |
| `key_words` | string | not null|


## `reported_photos`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `pin_id` | integer | not null, indexed, foreign key |
| `pin_user_id` | integer | not null, indexed, foreign key | 
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

## `comments`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `commented_id` | integer | not null, indexed, foreign key|
* `commented_id` this will be the id of the comment or post on which the comment was made

