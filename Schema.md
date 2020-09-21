# Users
| Column          | Data Type | Options               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| password_digest | string    | not null, unique      |
| session_token   | string    | not null, unique      |
| created_at      | datetime  | not null              |
| session_token   | datetime  | not null              |

# Questions
| Column      | Data Type | Options               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| title       | string    | not null              |   |   |
| body        | string    | not null              |   |   |
| author_id   | integer   | not null              |   |   |
| has_answers | boolean   | not null              |   |   |

# Answers
| Column      | Data Type | Options               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| title       | string    | not null              |   |   |
| body        | string    | not null              |   |   |
| author_id   | integer   | not null              |   |   |
| question_id | integer   | not null              |   |   |

# Votes
| Column      | Data Type | Options               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| question_id | integer   | not null              |   |   |
| answer_id   | integer   | not null              |   |   |
| user_id     | integer   | not null              |   |   |
