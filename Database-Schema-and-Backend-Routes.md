![image](https://user-images.githubusercontent.com/111596216/214366214-3987ad72-cd9b-435d-b2ee-09912fb2e707.png)

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string    | not null, unique          |
| user_name   | string    | not null, unique          |
| profile_pic | string    |                           |
| hash_password | string  | not null                  |


## Posts

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null                  |
| community_id | integer  | not null                  |
| text         | string   |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## Post_Images

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| post_id     | integer   | not null                  |
| image_url   | varchar   | not null                  |

## Post_Likes

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null                  |
| post_id     | integer   | not null                  |

## Saved_Posts

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null                  |
| post_id     | integer   | not null                  |


## Comments

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null                  |
| post_id     | integer   | not null                  |
| text         | string   |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## Comment_Likes

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null                  |
| comment_id  | integer   | not null                  |

## Communities

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null                  |
| name        | string    | not null                  |
| description | string    | not null                  |
| community_image | string |                          |
| community_header | string |                         |

## Community_Users

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null                  |
| community_id  | integer | not null                  |

## Community_Rules 

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| community_id | string   | not null                  |
| rule         | string   | not null                  |



