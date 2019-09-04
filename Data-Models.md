# Application Tables
- `PK`: Primary Key
- `FK`: Foreign Key
- `(U1)`: Unique Composite Key, Group 1
  
## ApplicationUser             
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | x️        | x️      | GUID               |         |
| Username          |       | x️        | x️      | string             |         |
| IsActive          |       | x️        |        | boolean            | true    |
| Email             |       | x️        | x️      | string             |         |
| CreatedDate       |       |          |        | datetime           | UTC-now |


## Comment        
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| CommentId         | PK    | x️        | x️      | int                |         |
| IdeaId            | PK/FK | x️        |        | Idea.Id            |         |
| CreatorId         | FK    | x️        | x️      | ApplicationUser.Id |         |
| Content           |       | x️        |        | string             |         |
| CreatedDate       |       |          |        | datetime           | UTC-now |
| LastModifiedDate  |       |          |        | datetime           | UTC-now |


## Idea
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | x️        | x️      | int                |         |
| CreatorId         | FK    | x️        | x️ (U1) | ApplicationUser.Id |         |
| Name              |       | x️        | x️ (U1) | string             |         |
| IsActive          |       | x️        |        | bool               | true    |
| PrivacyId         | FK    | x️        |        | IdeaPrivacy.Id     | 1       |
| Problem           |       |          |        | string             |         |
| Solution          |       |          |        | string             |         |
| Description       |       |          |        | string             |         |
| CreatedDate       |       |          |        | datetime           | UTC-now |
| LastModifiedDate  |       |          |        | datetime           | UTC-now |


----                                            
# Look Up Tables
Note that Look Up tables' primary keys `Id` are not identity (auto-increment).  In order to add new look up values, the new `Id` must be manually specified.  They also all have the following schema:

| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | x️        | x️      | int                |         |
| Name              |       | x️        | x️      | string             |         |
| Description       |       |          |        | string             |         |

## IdeaPrivacy           
| Id | Name         | Description                                              |
|----|--------------|----------------------------------------------------------|
|  1 | Private      | Can be viewed only by owner                              |
|  2 | Public       | Can be viewed by anybody                                 |



