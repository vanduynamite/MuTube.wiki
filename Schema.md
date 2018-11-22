# µTube Schema
## Tables
* users
* sessions
* videos
* comments
* likes
* views (bonus)
* subscriptions (bonus)
* likes polymorphic (bonus)

## `users`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| username | string | not null, indexed, unique |
| name | string | not null, indexed |
| user_image_url | string | |
| email | string | not null, indexed, unique |
| pw_digest | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `sessions`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| user_id | integer | not null, foreign key |
| token | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `videos`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| title | string | not null, indexed |
| description | text | |
| uploader_id | integer | not null, foreign key, indexed |
| video_url | string | not null, unique |
| thumb_url | string | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `comments`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| video_id | integer | not null, foreign key, indexed |
| user_id | integer | not null, foreign key, indexed |
| parent_comment_id | integer | foreign key, indexed **(bonus)** |
| body | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `likes`

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| is_dislike | boolean | not null, default: false |
| video_id | integer | not null, foreign key, indexed |
| user_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

`likes` will have scoped uniqueness on video_id and user_id.

## `views` (bonus)

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| video_id | integer | not null, foreign key, indexed |
| user_id | integer | foreign key: users.id, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `subscriptions` (bonus)

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| channel_id | integer | not null, foreign key, indexed |
| subscriber_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

`subscriptions` will have scoped uniqueness on subscriber_id and user_id.

## `likes` polymorphic (bonus)

| column | data type | details |
| ---    | ---       | ---     |
| id     | integer   | not null, primary key |
| is_dislike | boolean | not null, default: false |
| likeable_id | integer | not null, foreign key, indexed |
| likeable_type | string | not null, [video, user, comment] |
| user_id | integer | not null, foreign key: users.id, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
