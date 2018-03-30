# Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |

# Annotations 

| column name | data type | details                                           |
|-------------|-----------|---------------------------------------------------|
| id          | integer   | not null, primary key                             |
| body        | string    | not null                                          |
| author_id   | integer   | not null, foreign key (references users), indexed |
| song_id     | integer   | foreign key (references songs), indexed           |

# Comments 
| column name   | data type | details                                                |
|---------------|-----------|--------------------------------------------------------|
| id            | integer   | not null, primary key                                  |
| body          | string    | not null                                               |
| annotation_id | integer   | not null, foreign key (references annotation), indexed |
| user_id       | integer   | foreign key (references users), indexed                |