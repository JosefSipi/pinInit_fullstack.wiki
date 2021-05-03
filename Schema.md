`users`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `email` | string | not null, unique |
| `name` | string | not null |
| `username` | string | not null, unique (>2 && <21 ) |
| `bio` | text |  |
| `birthday` | date | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `name`
* index on `email`
* index on `session_token`

`boards`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `title` | string | not null, unique |
| `pins` | text |  |
| `follower_id` | integer | indexed, foreign key |
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* index on follower_id

`pins`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `pin_type` | text | not null |
| `uploader_id` | integer | indexed |
| `original_pinner_id` | integer | indexed |
| `title` | string | not null |
| `description` | text | limit: 500 |
| `board_id` | integer | not null, indexed|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* index on `uploader_id`
* index on `board_id`
* indexed on `original_pinner_id`
* `uploader_id` will exist if the pin's content was uploaded as apposed to repined from another user
* `pin_type` this will either be "repined" or "original"
* `original_pinner_id` will indicate the user_id of the pin's origin

`likes`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `liker_id` | integer | not null, indexed, foreign key |
| `likeable_id` | integer | not_null, indexed, foreign key|
| `likeable_type` | string | not_null, indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* index on `liker_id`
* index on `likeable_id`
* index on `likeable_type`
* `likeable_id` this will be the id of a comment, reply, or pin
* `likeable_type` this will be "pin", "comment", or "reply"

`comments`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `commenter_id` | integer | not null, indexed, foreign key |
| `body` | text | not null, limit: 500 |
| `commented_id` | integer | not null, indexed, foreign key|
| `commented_on_type` | string | not null |
| `root_poster_id` | integer | not null, indexed, foreign key|
| `root_post_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* index on `commenter_id`
* index on `commented_id`
* index on `root_poster_id`
* index on `root_post_id`
* `commented_id` this will be the id of the comment or post on which the comment was made
* `commented_on_type` this will be `comment` or `pin`
* `root_poster_id` this will be the `user_id` of the posts on which the comment is
* `root_post_id` this will be the pin_id of the root pin on which the comment is


`follows`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `follower_id` | integer | not null, indexed, foreign key |
| `followee_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* index on `follower_id`
* index on `followee_id`

# Bonuses

`profiler`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `user_id` | integer | not null, indexed |
| `key_words` | string | not null|
* index on `user_id`


`reported_photos`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
| `pin_id` | integer | not null, indexed, foreign key |
| `pin_user_id` | integer | not null, indexed, foreign key | 
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|
* index on `pin_id`
* index on `pin_user_id`
