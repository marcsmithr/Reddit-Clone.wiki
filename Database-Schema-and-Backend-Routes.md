![image](https://user-images.githubusercontent.com/111596216/214366214-3987ad72-cd9b-435d-b2ee-09912fb2e707.png)

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string    | not null, unique          |
| user_name   | string    | not null, unique          |
| profile_pic | string    |                           |
| hash_password | string    |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |