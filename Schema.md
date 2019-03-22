## Users
| column name   |  data type | details                  |
|---------------|------------|--------------------------|
|      id       |   integer  | not null, primary key    |
|    username   |  string    | not null, indexed, unique|
|    email      | string     | not null, indexed, unique|                         
|password_digest| string     |  not null                |
| session_token | string     | not null, indexed, unique|  
| created_at    | datetime   | not null                 |
| updated_at    | datetime   | not null                 |

## Posts
| column name   |  data type | details                                       |
|---------------|------------|-----------------------------------------------|
|      id       |   integer  | not null, primary key                         |
|  content      | text       | not null                                      |
| type          | string     | not null                                      |
| author_id     | integer    | not null, foreign key (Users), indexed        |
| created_at    | datetime   | not null                                      |
| updated_at    | datetime   | not null                                      |

## Follows
| column name   |  data type | details                                       |
|---------------|------------|-----------------------------------------------|
|      id       |   integer  | not null, primary key                         |
|  followed_id  | integer    | not null, foreign key (Users), indexed        |
|  follower_id  | integer    | not null, foreign key (Users), indexed        |
| created_at    | datetime   | not null                                      |
| updated_at    | datetime   | not null                                      |

(Combinations of followers and followed_users must be unique)

## Likes
| column name   |  data type | details                                       |
|---------------|------------|-----------------------------------------------|
|      id       |   integer  | not null, primary key                         |
|  post_id      | integer    | not null, foreign key (Posts), indexed        |
|  user_id      | integer    | not null, foreign key (Users), indexed        |
| created_at    | datetime   | not null                                      |
| updated_at    | datetime   | not null                                      |