## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `fname` | string    | not null                  |
| `lname` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |]
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `reservations`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `checkin_date` | datetime  | not null                       |
| `checkout_date` | datetime  | not null                       |
| `num_guests`      | integer   | not null                       |
| `user_id`        | integer   | not null, indexed, foreign_key |
| `property_id`    | integer   | not null, indexed, foreign_key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* user_id references user
* property_id references property

## `properties`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `lng`   | decimal    | {:precision=>10, :scale=>6}, null null         |
| `lat`   | decimal    | {:precision=>10, :scale=>6}, not null   |
| `description`   | text    | not null                       |
| `max_guests` | integer    | not null                  |
| `num_bedrooms` | integer    | not null                  |
| `num_beds` | integer    | not null                  |
| `num_baths` | integer    | not null                  |
| `price`      | integer   | not null                       |
| `city`      | string   | not null                       |
| `image_urls`    | array   | not null|
| `user_id`    | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* user_id references user, aliased as hosts
* review_id references reviews, shows all reviews for a particular property

## `reviews`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`      | text      | not null                       |
| `user_id`     | integer   | not null, indexed, foreign_key |
| `host_id`     | integer   | not null, indexed, foreign_key |
| `property_id` | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* user_id and host_id references user table, aliased for users and hosts
* property_id references property

## Bonus `fees`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `location`      | string      | not null                       |
| `fees`     | integer   | not null|
| `property_id` | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* location specific fees and taxes 
