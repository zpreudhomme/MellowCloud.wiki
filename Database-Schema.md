# Database Schema

## `Users`
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string        | not null              |
| email          | string        | not null, isEmail     |
| hashedPassword | binary string | not null              |
| profilePhoto   | string        |                       |

## `Comments`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| content     | text      | not null              |
| userId      | int       | not null, foreign key |
| trackId     | int       | not null, foreign key |

- `userId` references `id` from `users`
- `trackId` references `id` from `tracks`

## `Tracks`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| title       | string    | not null              |
| artist      | string    | not null              |
| artwork     | string    |                       |
| source      | string    | not null              |