`users`
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |
| `email`          | string | not null, indexed, unique |
| `password_digest` | string      | not null |
| `session_token` | string      | not null, indexed, unique |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `email, unique: true`
* index on `session_token, unique: true`

`dtcoffees`
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `name`        | string | not null, indexed, unique |
| `description`   | text | not null |
| `roast`   | integer | not null, range(1-5) |
|`roaster_id`| integer|not null, foreign key|
|`single_origin`| boolean| not null|
|`weight`| integer| not null|
|`price`| float | not null|
|`flavors`| string | not null|
| `fair_trade`| boolean| not null|
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `name, unique: true`
* foreign_key `roaster_id` references `roasters`

`roasters`
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |
| `name`        | string | not null, indexed, unique |
| `lat`      | integer | not null |
| `lng`      | integer | not null |
| `description`   | text | not null |
| `fun_fact`   | text | not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `name, unique: true`

`taste_profiles`
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |
| `user_id`       | integer | not null, foreign key, unique |
| `experience_level` | integer | not null, range(1-4) |
| `brew_method` | string | not null |
| `additions` | string | not null|
|`roast`| integer | not null, range(1-3)|
|`taste`| string | not null |
|`ground`| boolean| not null|
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `user_id, unique: true`
* foreign_key `user_id` references `users`

`matches`
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `user_id`     | integer | not null, foreign key |
| `coffee_id`   | integer | not null, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `name, unique: true`
* foreign_key `coffee_id` references `dtcoffees`

`cart`
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `user_id`     | integer | not null, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `user_id, unique: true`
* foreign_key `user_id` references `user`


`cart_item`
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `cart_id`     | integer | not null, foreign key |
| `coffee_id`    | integer | not null, foreign key |
| `quantity`    | integer | not null, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

* foreign_key `cart_id` references `carts`

