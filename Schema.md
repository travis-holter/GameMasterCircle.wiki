# Users
| Column          | Data Type | Options               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| password_digest | string    | not null, unique      |
| session_token   | string    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

# Questions
| Column      | Data Type | Options               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| body        | string    | not null              |
| author_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

# Answers
| Column      | Data Type | Options               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| body        | string    | not null              |
| author_id   | integer   | not null              |
| question_id | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

# Votes
| Column       | Data Type | Options               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| question_id  | integer   | not null              |
| answer_id    | integer   | not null              |
| user_id      | integer   | not null              |
| is_upvote    | boolean   | not null              |
| votable_id   | integer   | can be null           |
| votable_type | string    | can be null           |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
