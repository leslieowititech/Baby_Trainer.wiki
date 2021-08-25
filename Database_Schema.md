## Users 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | string | NOT NULL | |
| email | string | NOT NULL, UNIQUE | |
| hashed_password | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | | 

## Babies 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| name | string | NOT NULL | |
| birthday | timestamp | NOT NULL| |
| user_id | integer | NOT NULL | FK |

## Charts 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| feed_id | integer | NOT NULL | FK |
| diaper_id | integer | NOT NULL| FK |
| sleep_id | integer | NOT NULL | FK |

### SQLAlchemy Associations
- `Babies` belongs to many `Users`
- `Users` has many `Babies`


## Feeds
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| type | string | NOT NULL | |
| feed_time | timestamp | NOT NULL | |
| amount | integer |  NULL | |
| user_id | integer | NOT NULL | FK |
| baby_id | integer | NOT NULL | FK |

### SQLAlchemy Associations
- `Feeds` belongs to `Babies`
- `Babies` has many `Feeds`

## Diapers
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| type | string | NOT NULL | |
| change_time | timestamp | NOT NULL | |
| user_id | integer | NOT NULL | FK |
| baby_id | integer | NOT NULL | FK |

### SQLAlchemy Associations
- `Diapers` belongs to `Babies`
- `Babies` has many `Diapers`

## Sleep_Schedules
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| sleep_time | timestamp | NOT NULL | |
| user_id | integer | NOT NULL | FK |
| baby_id | integer | NOT NULL | FK |

### SQLAlchemy Associations
- `Sleep_Schedules` belongs to `Babies`
- `Babies` has many `Sleep_Schedules`
