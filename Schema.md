# Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

# Videos
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| description | text      | not null                       |
| uploader_id | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

# Video Likes
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| liker_id    | integer   | not null, indexed, foreign key |
| video_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

# Comments
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| title             | string    | not null                       |
| body              | text      | not null                       |
| commenter_id      | integer   | not null, indexed, foreign key |
| parent_comment_id | integer   |                                |
| video_id          | integer   | not null, indexed, foreign key |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

# Comment Likes
| column name  | data type | details                        |
|------------- |-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| liker_id     | integer   | not null, indexed, foreign key |
| video_id     | integer   | not null, indexed, foreign key |
| comment_id   | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

# Subcribers
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| subscriber_id | integer   | not null, indexed, foreign key |
| channel_id    | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |
