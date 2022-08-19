## Users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userName    | text      | not null              |
| email       | text      | not null, unique      |
| password    | text      | not null              |


## Perfumes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId       | integer  | not null, foreign key| 
| name        | string    | not null              |
| brand       | string    | not null              |
| perfumer    | string    | not null              |
| perfumeImg  | string    | not null                      |


## Comments

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| userId       | integer   | not null, foreign key |             
| perfumeId    | integer   | not null, foreign key |
| comment      | string    | not null              |