# Database Schema

A sophisticated tagging system allows for creative usage of a small amount of data. 
[Link to schema diagram](https://dbdiagram.io/d/6033a91ffcdcb6230b20eca9)

***



`Users`
| <!-- -->    | <!-- -->    |
|-------------|-------------|
| id        | int         |
| full-name         | char         |
| email         | varchar         |
| hashedPassword         | string         |
| createdAt         | timestamp        |
| progressPhotoUrl         | varchar         |

Users has many steps. 

`Steps`
| <!-- -->    | <!-- -->    |
|-------------|-------------|
| id        | PK         |
| userId         | fk         |
| singleStep        | char         |
| tags         | array       |
| lengthInMinutes         | int         |
| type         | char         |
| startDate         | date         |
| emptyDate         | date         |
| sizeinFlOz         | int         |
| mon         | boolean         |
| tues         | boolean         |
| wed         | boolean         |
| thur         | boolean         |
| fri         | boolean         |
| sat         | boolean         |
| sun         | boolean         |
| night         | boolean         |
| morning         | boolean         |
| activeIngredients         | char        |













