DB schema

# Users Table 

| id              | bigint  | not null | primary key |        |
|-----------------|---------|----------|-------------|--------|
| `username`      | string  | not null | indexed     | unique |
| `email`           | string  | not null | indexed     | unique |
| `password_digest` | string  | not null |             |        |
| `session_token`   | string  | not null | indexed     | unique |

- index on `username`, unqiue: true 
- index on `email`, unique: true 
- index on `session_token`, unique: true
- has many `:playlists` 


# Playlist Table 

| id            | bigint | not null | primary key |             |
|---------------|--------|----------|-------------|-------------|
| `username_id`   | bigint | not null | indexed     | foreign_key |
| `playlist_id`   | bigint | not null | indexed     | foreign_key |
| `playlist_name` | string | not null |             |             |

- `username_id` references users
- `playlist_id` references playlists
- has many `:songs`
- has many `:followers`
- has many `:artists` 
- belongs_to `:user`


# Songs Table 

| id       | bigint | not null | primary key |             |
|----------|--------|----------|-------------|-------------|
| `song_id`  | bigint | not null | indexed     | foreign_key |
| `album_id` | bigint | not null | indexed     | foreign_key |
| `name`     | string | not null |             |             |

- song_id references `:songs`  
- album_id references `:albums` 
- belongs_to `:album` 
- has_many `:likes` 

# Albums Table 

| id          | bigint | not null | primary key |             |
|-------------|--------|----------|-------------|-------------|
| `user_id`     | bigint | not null | indexed     | foreign_key |
| `artist_id`   | bigint | not null | indexed     | foreign_key |
| `album_id`    | bigint | not null | indexed     | foreign_key |

- `user_id` references `:users`
- `album_id` references `:albums`
- has_many `:likes` 
- belongs_to `:artist` 

# Artists Table 

| id        | bigint | not null | primary key |             |
|-----------|--------|----------|-------------|-------------|
| `artist_id` | bigint | not null | indexed     | foreign_key |

- `artist_id` references `:artists`
- belongs_to `:users`
- has_many `:albums` 
- has_many `:songs` 

