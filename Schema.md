# Schema


### Users
| Column Name        | Data Type          | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key |
| username | string | not null, indexed, unique|
| email | string | not null, indexed, unique|
| password_digest | string | not null|
| session_token | string | not null, indexed, unique|
| created_at | datetime | not null|
| updated_at | datetime | not null|

* Index on username, unique: true
* Index on email, unique: true
* Index on sesion_token unique: true


### Articles
| Column Name        | Data Type          | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key |
| article_url | string | not null|
| description | text |
| article_id | integer | not null, indexed, foreign key|
| author_id | integer | not null, indexed, foreign key|
| created_at | datetime | not null|
| updated_at | datetime | not null|

* author_id references users
* article_id references articles
* Index on [:author_id, :article_id]

### Claps/applause (likes)
| Column Name        | Data Type          | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key|
| article_id | integer | not null, indexed, foreign key|
| counter | integer | not null|
| created_at | datetime | not null|
| updated_at | datetime | not null|

* user_id references users
* article_id references articles
* Index on [:user_id, :article_id], unique: true

### Responses (comments)
| Column Name        | Data Type          | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key |
| body | text | not null|
| user_id | integer | not null, indexed, foreign key|
| article_id | integer | not null, indexed, foreign key|
| created_at | datetime| not null|
| updated_at | datetime| not null|

* user_id references users
* article_id references articles
* Index on [:user_id, :article_id], unique: true









