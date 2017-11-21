# Database Schema

## artists

| column name                 | data type | details                            |
|-----------------------------|-----------|------------------------------------|
| `id`                        | integer   | not null, primary key              |
| `email`                     | string    | not null, unique, indexed          |
| `name`                      | string    | not null, indexed                  |
| `image_url`                 | string    |                                    |
| `bio`                       | text      |                                    |
| `session_token`             | string    | not null, indexed                  |
| `password_digest`           | string    | not null                           |
| `created_at` / `updated_at` | datetime  | not null                           |

## tracks

| column name                 | data type | details                            |
|-----------------------------|-----------|------------------------------------|
| `id`                        | integer   | not null, primary key              |
| `artistId`                  | integer   | not null, foreign key, indexed     |
| `title`                     | string    | not null                           |
| `album`                     | string    |                                    |
| `description`               | text      |                                    |
| `image_url`                 | string    |                                    |
| `audio_url`                 | string    | not null                           |
| `created_at` / `updated_at` | datetime  | not null                           |

## comments

| column name                 | data type | details                            |
|-----------------------------|-----------|------------------------------------|
| `id`                        | integer   | not null, primary key              |
| `authorId`                  | integer   | not null, foreign key, indexed     |
| `trackId`                   | integer   | not null, foreign key, indexed     |
| `body`                      | string    | not null                           |
| `created_at` / `updated_at` | datetime  | not null                           |


_______________________________________________________________________________

## Bonus: follows

| column name                 | data type | details                            |
|-----------------------------|-----------|------------------------------------|
| `id`                        | integer   | not null, primary key              |
| `followerId`                | integer   | not null, foreign key, indexed     |
| `followeeId`                | integer   | not null, foreign key, indexed     |
| `created_at` / `updated_at` | datetime  | not null                           |
