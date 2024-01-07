DB schema

# Users Table 

| id              | bigint  | not null | primary key |        |
|-----------------|---------|----------|-------------|--------|
| username        | string  | not null | indexed     | unique |
| email           | string  | not null | indexed     | unique |
| password_digest | string  | not null |             |        |
| session_token   | string  | not null | indexed     | unique |

- index on username, unqiue: true 
- index on email, unique: true 
- index on session_token, unique: true
- has many :playlists 


# Playlist Table 

| id            | bigint | not null | primary key |             |
|---------------|--------|----------|-------------|-------------|
| username_id   | bigint | not null | indexed     | foreign_key |
| playlist_id   | bigint | not null | indexed     | foreign_key |
| playlist_name | string | not null |             |             |

- username_id references users
- playlist_id references playlists
- has many :songs
- has many :followers
- has many :artists 
- belongs_to :user 


# Songs Table 


# Followers Table 
# Artists Table 
