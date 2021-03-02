## [](#users)`users`

| column name      | data type   | details                        |
| ---------------- | ----------- | ------------------------------ |
| `id`             | integer     | notNull, primaryKey            |
| `name`           | string(40)  | notNull                        |
| `username`       | string(40)  | notNull, unique                |
| `hashedPassword` | string      | notNull                        |
| `email`          | string(255) | notNull, unique                |
| `createdAt`      | datetime    | notNull                        |
| `updatedAt`      | datetime    | notNull                        |

- SQL  `hasMany` `lifts` association


## [](#lifts)`lifts`

| column name   | data type     | details                                                    |
| ------------- | ------------- | ---------------------------------------------------------- |
| `id`          | integer       | notNull, primaryKey                                        |
| `title`       | string(50)    | notNull, unique                                            |
| `description` | textarea(256) |                                                            |
| `bodyPart`    | select        | notNull, choices="shoulders, abs, arms, chest, back, legs" |
| `userId`      | integer       | notNull, foreignKey                                        |
| `createdAt`   | datetime      | notNull                                                    |
| `updatedAt`   | datetime      | notNull                                                    |

- SQL `hasMany` `stats` association
- SQL `belongsTo` `users` association

## [](#stats)`stats`

| column name   | data type     | details                               |
| ------------- | ------------- | ------------------------------------- |
| `id`          | integer       | notNull, primaryKey                   |
| `sets`        | integer       | notNull                               |
| `reps`        | integer       | notNull                               |
| `weight`      | integer       | notNull                               |
| `date`        | date          | notNull                               |
| `difficulty`  | string        | notNull, choices="easy, medium, hard" |
| `notes`       | textarea(256) |                                       |
| `liftId`      | integer       | notNull, foreignKey                   |
| `createdAt`   | datetime      | notNull                               |
| `updatedAt`   | datetime      | notNull                               |

- SQL `belongsTo` `lifts` association
