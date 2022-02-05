![LeetUp Schema](https://user-images.githubusercontent.com/92398763/152627398-9e3054d8-e7a3-4df4-89be-ba482a351b68.png)

## `Users`
| Column Name    | Data Type    | Constraints           |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| username       | varchar(30)  | unique, not null      |
| email          | varchar(256) | unique, not null      |
| hashedPassword | binaryString | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

## `Rsvps`
| Column Name    | Data Type    | Constraints           |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| eventId        | integer      | foreign key, not null |
| userId         | integer      | foreign key, not null |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |
* `eventId` references `Events` table
* `userId` references `Users` table

## `UserGroups`
| Column Name    | Data Type    | Constraints           |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| userId         | integer      | foreign key, not null |
| groupId        | integer      | foreign key, not null |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |
* `userId` references `Users` table
* `groupId` references `Groups` table

## `Groups`
| Column Name    | Data Type    | Constraints           |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| name           | varchar(80)  | not null              |
| type           | varchar(50)  |                       |
| details        | text         |                       |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

## `Events`
| Column Name    | Data Type    | Constraints           |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| hostId         | integer      | foreign key, not null |
| venueId        | integer      | foreign key, not null |
| categoryId     | integer      | foreign key, not null |
| name           | varchar(80)  | not null              |
| date           | datetime     | not null              |
| capacity       | integer      | not null              |
| image          | varchar(255) |                       |
| details        | text         |                       |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |
* `hostId` references `Users` table
* `venueId` references `Venues` table
* `categoryId` references `Groups` table

## `Venues`
| Column Name    | Data Type    | Constraints           |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| name           | varchar(80)  | not null              |
| address        | varchar(255) | not null              |
| city           | varchar(255) |                       |
| state          | varchar(20)  |                       |
| zipCode        | varchar(10)  |                       |
| lat            | decimal      |                       |
| long           | decimal      |                       |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |