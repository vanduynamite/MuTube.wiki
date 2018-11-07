# µTube Schema
## Tables
* users
* sessions
* videos (this will be the hard part)
* views
* comments
* likes
* subscribers (bonus)
* likes polymorphic (bonus)

## `users`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `sessions`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| user_id | integer | not null, foreign key: users.id |
| session_token | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `videos`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| user_id | integer | not null, foreign key: users.id, indexed |
| url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `views`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| video_id | integer | not null, foreign key: videos.id, indexed |
| user_id | integer | foreign key: users.id, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `comments`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| video_id | integer | not null, foreign key: videos.id, indexed |
| user_id | integer | not null, foreign key: users.id, indexed |
| parent_comment_id | integer | foreign key: comments.id, indexed |
| body | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `likes`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| video_id | integer | not null, foreign key: videos.id, indexed |
| user_id | integer | not null, foreign key: users.id, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `subscribers` (bonus)

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| user_id | integer | not null, foreign key: users.id, indexed |
| subscriber_id | integer | not null, foreign key: users.id, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `likes` polymorphic (bonus)

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| liekable_id | integer | not null, foreign key: videos.id / comments.id / users.id, indexed |
| liekable_type | string | not null|
| user_id | integer | not null, foreign key: users.id, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
