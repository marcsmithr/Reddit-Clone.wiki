
![image](https://user-images.githubusercontent.com/111596216/218147549-5511a5ac-ef7f-4597-82ea-ba7a16863963.png)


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
| user_id     | integer   | not null, foreign key     |
| community_id | integer  | not null, foreign key     |
| text         | string   |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* `user_id` references `users` table
* `community_id` references `Communities` table

## Post_Images

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| post_id     | integer   | not null, foreign key     |
| image_url   | varchar   | not null                  |

* `post_id` references `Posts` table

## Post_Likes

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null, foreign key     |
| post_id     | integer   | not null, foreign key     |

* `user_id` references `users` table
* `post_id` references `Posts` table

## Saved_Posts

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null, foreign key     |
| post_id     | integer   | not null, foreign key     |

* `user_id` references `users` table
* `post_id` references `Posts` table

## Comments

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| post_id     | integer   | not null, foreign key     |
| parent_id   | integer   |  foreign key              |
| text         | string   |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* `user_id` references `users` table
* `post_id` references `Posts` table
* `parent_id` references `Comments` table

## Comment_Likes

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null, foreign key     |
| comment_id  | integer   | not null, foreign key     |

* `user_id` references `users` table
* `comment_id` references `Comments` table

## Communities

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null, foreign key     |
| name        | string    | not null                  |
| description | string    | not null                  |
| community_image | string |                          |
| community_header | string |                         |

* `owner_id` references `users` table

## Community_Users

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null, foreign key     |
| community_id | integer | not null, foreign key     |
| is_mod      | boolean | not null                   |

* `user_id` references `users` table
* `community_id` references `Communities` table

## Community_Rules 

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| community_id | string   | not null, foreign key     |
| rule         | string   | not null                  |

* `community_id` references `Communities` table

## Community_Rules 

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| community_id | string   | not null, foreign key     |
| tag          | string   | not null                  |

* `community_id` references `Communities` table

