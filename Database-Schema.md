Users
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |
| `email`          | string | not null, indexed, unique |
| `username`        | string | not null, indexed, unique |
| `password_digest` | string      | not null |
| `session_token` | string      | not null, indexed, unique |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

Coffees
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `name`        | string | not null, indexed, unique |
| `description`   | text | not null |
| `roast`   | integer | not null, range(1-5) |
|`flavor` |array| not null|
|`roaster_id`| integer|not null, foreign key|
|`single_origin`| boolean| not null|
|`weight`| integer| not null|
|`grind`| integer| allow null|
|`price`| float | not null|
| `fair_trade`| boolean| not null|
| `image_link` | string | not null|
Likes
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `user_id`     | integer | not null, foreign key |
| `coffee_id`     | integer | not null, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

Roasters
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |
| `name`        | string | not null, indexed, unique |
| `location`      | string | not null |
| `description`   | text | not null |
| `fun_fact`   | text | not null |

Taste Profiles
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





Matches
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `user_id`     | integer | not null, foreign key |
| `coffee_id`     | integer | not null, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

Cart
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `user_id`     | integer | not null, foreign key |
| `coffee_id`     | integer | not null, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |