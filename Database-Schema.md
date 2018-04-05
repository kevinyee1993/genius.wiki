# Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `username`    | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
| `img_url`         | string    |                   |

# Tracks

| column name | data type | details                                 |
|-------------|-----------|-----------------------------------------|
| `id`          | integer   | not null, primary key                   |
| `author_id`   | integer   | foreign key, indexed                    |
| `img_url`     | string    | not null                                |
| `title`       | string    | not null, unique                        |
| `lyrics`      | text      | not null                                |
| `album`      | string      |                                 |
| `artist`      | string      | not null                                |
| `created_at`  | datetime  | not null                                |
| `updated_at`  | datetime  | not null                                |

* `author_id` references users

# Annotation_tracker
| column name      | data type | details                      |
|------------------|-----------|------------------------------|
| `id`               | integer   | not null, primary key        |
| `start_char_index` | integer   | not null, unique             |
| `end_char_index`   | integer   | not null, unique             |
| `annotation_id`    | integer   | foreign key, indexed, unique |
| `track_id`         | integer   | foreign key, indexed |
* `track_id` references tracks
* `annotation_id` references annotations


# Annotations 

| column name | data type | details                                           |
|-------------|-----------|---------------------------------------------------|
| `id`          | integer   | not null, primary key                             |
| `body`        | text    | not null                                          |
| `author_id`   | integer   | not null, foreign key, indexed                    |
| `track_id`    | integer   | foreign key, indexed                              |

* `author_id` references users
* `track_id` references tracks

# Track Comments 
| column name   | data type | details                                                |
|---------------|-----------|--------------------------------------------------------|
| `id`            | integer   | not null, primary key                                  |
| `body`          | text    | not null                                               |
| `track_id`      | integer   | not null, foreign key, indexed                         |
| `author_id`     | integer   | foreign key, indexed                                   |

* `track_id` references tracks
* `author_id` references users

# Annotation Comments 
| column name   | data type | details                                                |
|---------------|-----------|--------------------------------------------------------|
| `id`            | integer   | not null, primary key                                  |
| `body`          | text    | not null                                               |
| `annotation_id` | integer   | not null, foreign key, indexed                         |
| `author_id`     | integer   | foreign key, indexed                                   |

* `annotation_id` references annotations
* `author_id` references users

# Comment Upvotes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `upvote_quantity` | integer | not null, inclusion: [-1, 1] |
| `author_id`   | integer   | foreign key, indexed, unique   |
| `comment_id`  | integer   | foreign key, indexed           |


* `author_id` references user
* `comment_id` references comment
* index on `[:comment_id, :author_id]`, unique: true

# Annotation Upvotes
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key  |
| `upvote_quantity` | integer | not null, inclusion: [-1 , 1] |
| `user_id`       | integer   | foreign key, indexed   |
| `annotation_id` | integer   | foreign key, indexed           |

* `author_id` references user
* `annotation_id` references annotation
* index on `[:user_id, :annotation_id]`, unique: true