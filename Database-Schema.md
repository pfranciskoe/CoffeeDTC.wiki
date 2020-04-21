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
|`region`|string| not null|
|`country`|string| not null|
|`single_origin`| boolean| not null|
|`weight`| integer| not null|
| `fair_trade`| boolean| not null|

Likes
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`          | integer | not null, primary key |
| `user_id`     | integer | not null, foreign key |
| `coffee_id`     | integer | not null, foreign key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

Orders
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |

Roasters
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |

Taste Profiles
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |

Matches
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |

Cart
| Column Name   | Data Type       | Details|
| ------------- |:-------------| -----|
| `id`            | integer | not null, primary key |