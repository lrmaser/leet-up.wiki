![LeetUp Schema (1)](https://user-images.githubusercontent.com/92398763/152845975-957b42d0-7103-4780-9c45-2b297f933164.png)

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
| categoryId     | integer      | foreign key, not null |
| name           | varchar(80)  | not null              |
| date           | datetime     | not null              |
| capacity       | integer      | not null              |
| image          | text         |                       |
| details        | text         |                       |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |
* `hostId` references `Users` table
* `categoryId` references `Groups` table