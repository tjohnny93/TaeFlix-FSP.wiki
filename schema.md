# Database Schema
## `users`

| Column Name      | Data Type  |Details                    |
| :----------------|:----------:|:--------------------------|
| `id`             | integer    | not null, primary key     |
| `email`          | string     | not null, indexed, unique |
| `profile_name`   | string     | not null                  |
| `password_digest`| string     | not null                  |
| `session_token`  | string     | not null, indexed, unique |
| `created_at`     | datetime   | not null                  |
| `updated_at`     | datetime   | not null                  |

- index on `email`, `unique: true`
- index on `session_token`, `unique: true`

## `contents`

| Column Name      | Data Type  |Details                    |
| :----------------|:----------:|:--------------------------|
| `id`             | integer    | not null, primary key     |
| `type`           | string     | not null, indexed         |
| `title`          | string     | not null, indexed         |
| `description`    | text       | not null                  |
| `genre`          | string     | not null, indexed         |
| `year`           | integer    | not null                  |
| `rating`         | string     | not null                  |
| `created_at`     | datetime   | not null                  |
| `updated_at`     | datetime   | not null                  |

- index on `type`
- index on `title`
- index on `genre`

## `lists`

| Column Name      | Data Type  |Details                         |
| :----------------|:----------:|:-------------------------------|
| `id`             | integer    | not null, primary key          |
| `user_id`        | integer    | not null, indexed, foreign key |
| `content_id`     | integer    | not null, indexed, foreign key |
| `created_at`     | datetime   | not null                       |
| `updated_at`     | datetime   | not null                       |

- `user_id` references `users`
- `content_id` references `contents`
- index on `user_id`
- index on `content_id`
