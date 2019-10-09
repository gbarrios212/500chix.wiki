# Database Schema


## `users`

| column name | data type | details | 
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true` 
* index on `email, unique: true`
* index on `session_token, unique: true`
* associations:
  * has many `photos`, optional: true 
    * has many `likes` through `photos`
    * has many `comments` through `photos` 
  * has many `galleries`
  * has many `followers` 
  * has many `followings` 


## `photos`
| column name | data type | details | 
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `location` | string | not null |
| `lat` | float | |
| `long` | float | |
| `date_taken` | date | |
| `camera` | string | |
| `lens` | string | |
| `focal_length` | string | |
| `aperture` | string | |
| `shutter_speed` | string | |
| `iso` | string | |
| `description` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`
* index on `:author_id, unique: true`
* index on `:category_id`
* associations:
  * has one `author` 
  * has many `likes`
  * has many `comments` 
  * has many `follows` through `author` 
  * has many `photo_galleries`, optional: true 
  * has many `galleries` through `photo_galleries`, optional: true


## `galleries`
| column name | data type | details | 
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `description` | text |  |
| `author_id` | int | not null |

* `author_id` references `users` 
* associations:
  * belongs to `user` 
  * has many `gallery_photos`, optional: true 
  * has many `photos` through `gallery_photos`, optional: true

## `galleries_photos`
| column name | data type | details | 
| :--- | :--- | :--- |
| `id` | int | not null, primary key |
| `gallery_id` | int| foreign key |
| `photo_id` | int | foreign key |
* `gallery_id` references `gallery`
* `photo_id` references `photo`
* index on `[:gallery_id, :photo_id], unique: true`

## `likes`
| column name | data type | details | 
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `photo_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:user_id, :photo_id], unique: true`
* `user_id` references `users`
* `photo_id` references `photos`
* associations:
  * belongs to one `photo` 
  * belongs to one `user`
  * belongs to one `author` through `photo` 


## `comments`
| column name | data type | details | 
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `photo_id` | integer | not null, indexed, foreign key |
| `parent_comment_id` | integer | indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`
* `photo_id` references `photos`
* `parent_comment_id` references `comments`
* index on `parent_comment_id`
* associations:
  * has one `parent_comment_id`, optional: true
  * belongs to `photo`
  * has one `author`
  * has many `replies`

## `follows`
| column name | data type | details | 
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `following_id` | integer | not null, indexed, foreign key |
| `follower_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `following_id` references `users`
* `follower_id` references `users`
* index on `[:following_id, :follower_id], unique: true`

## `categories` (bonus)
| column name | data type | details | 
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


### Bonus: Tags, Discover, Notifications