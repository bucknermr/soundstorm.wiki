# Database Schema

## users

| column name                 | data type | details                   |
|-----------------------------|-----------|---------------------------|
| `id`                        | integer   | not null, primary key     |
| `email`                     | string    | not null, unique, indexed |
| `username`                  | string    | not null, unique, indexed |
| `session_token`             | string    | not null, indexed         |
| `password_digest`           | string    | not null                  |
| `created_at` / `updated_at` | datetime  | not null                  |
