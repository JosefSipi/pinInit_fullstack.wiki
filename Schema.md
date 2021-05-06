## `users`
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
| `pinner_id` | integer | indexed |
| `title` | string | not null |
| `description` | text | limit: 500 |
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* `pinner_id` user id of the user who originally created pin

## `repins`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key|
| `board_id` | integer | not null, foreign key|
| `pin_id` | integer | not null, foreign key|
* connects a board to a pin (a repin)

## `boards_pins_joins`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key|
| `pin_id` | integer | not null, indexed|
| `board_id` | integer | not null, indexed|
| `notes` | text |  |
* `notes` a user can add a note to a pin on a specific board (notes can only be made on pin's of the current user and are only visible to current user)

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
| `follow_id` | integer | not null, indexed, foreign key| 
| `follow_type` | string | not null|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* `follower_id` id of the user that is doing the following
* `follow_id` an id for this specific follow type
* `follow_type` would be "board" or "user"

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

