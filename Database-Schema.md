## Users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | text      | not null              |
| email       | text      | not null, unique      |
| password    | text      | not null              |


## Perfumes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId       | integer  | not null, foreign key| 
| name        | string    | not null              |
| brand       | string    | not null              |
| masterPerfumer   | string    | not null              |
| scentProfile   | string    | not null              |
| description   | string    | not null              |
| perfumeImg  | string    | not null                      |

* `userId` references `Users` table


## Comments

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| userId       | integer   | not null, foreign key |             
| perfumeId    | integer   | not null, foreign key |
| comment      | string    | not null              |

* `userId` references `Users` table
* `perfumeId` references `Perfumes` table

<img width="850" alt="Screen Shot 2023-01-21 at 12 54 17 PM" src="https://user-images.githubusercontent.com/77522504/213860756-3da53052-25a4-4b7b-9d5b-037bd74cd84d.png">


