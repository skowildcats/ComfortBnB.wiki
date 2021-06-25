## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `review_id`           | integer    | not null, indexed, foreign_key |
| `user_review_id`           | integer    | not null, indexed, foreign_key |
| `host_review_id`           | integer    | not null, indexed, foreign_key |
| `reservation_id`           | integer    | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* review_id references reviews, shows all of a user's reviews
* user_review_id references reviews, shows all of a reviews given to user
* host_review_id references reviews, shows all of a reviews given to host
* reservation_id references reservations, points to all of user's reservations, past, present or future


## `reservations`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `length_of_stay` | datetime  | not null                       |
| `occupants`      | integer   | not null                       |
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
| `location`   | string    | not null                       |
| `description`   | text    | not null                       |
| `amenities`   | array    | not null                       |
| `price`      | integer   | not null                       |
| `user_id`    | integer   | not null, indexed, foreign_key |
| `review_id`    | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* user_id references user, aliased as hosts
* review_id references reviews, shows all reviews for a particular property

## `reviews`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `review`      | text      | not null                       |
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
