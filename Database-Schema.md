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
| `description`        | string | not null, indexed, unique |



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