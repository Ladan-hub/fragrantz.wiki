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


<img width="1043" alt="Screen Shot 2022-08-20 at 3 50 00 AM" src="https://user-images.githubusercontent.com/77522504/185718868-d5ba016c-8076-4c0b-854a-c0210a9a00ad.png">
