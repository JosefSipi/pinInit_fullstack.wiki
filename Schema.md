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
|  |  |  |

`pins`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
|  |  |  |


`likes`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
|  |  |  |

`comments`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
|  |  |  |

`follows`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
|  |  |  |


# Bonuses

`profiler`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
|  |  |  |

`reported_photos`
| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary_key |
|  |  |  |
