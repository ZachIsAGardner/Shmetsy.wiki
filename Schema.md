## users

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null | primary key |
| username | string | not null | indexed |
| email string | not null | unique |
| img_url | string | not null |
| password_digest | string | not null |
| session_token | string | not null | indexed | unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## cart item

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null | primary key |
| user_id | integer | not null |
| listing_id | integer | not null |
| quantity | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## listings

| column name | data type | details |
| --- | --- | --- |
| id | integer not null | primary key |
| title | string | not null | |
| description | string | not null | |
| shop_id | integer | not null |
| owner_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## reviews

| column name | data type | details |
| --- | --- | --- |
| id | integer not null | primary key |
| user_id | integer | not null |
| listing_id | integer | not null |
| body | string | not null |
| rating | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## shop

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null | primary key |
| img_url | string | not null |
| shopname | string | not null | indexed |
| description | string |
| sales | integer |
| location | string |
| owner_id | integer | not null | unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
