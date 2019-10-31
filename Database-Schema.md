# `Users`      
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many :projects (created by user)
* has_many :backed_projects (pledged by user)

# `Support`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `backer_id`   | integer   | not null, indexed, foreign key |
| `reward_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* belongs_to :backer (user)
* belongs_to :reward
# `Categories` 
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `category_name` | string    | not null, indexed     |

# `Projects` 
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `title`         | string    | not null, indexed, unique      |
| `sub_title`     | string    | not null                       |
| `total_pledged` | integer   | not null                       |
| `goal_amount`   | integer   | not null                       |
| `num_backers`   | integer   | not null                       |
| `days_left`     | integer   | not null                       |
| `loved`         | boolean   | not null                       |
| `location`      | sttring   | not null                       |
| `campaign`      | text      | not null                       |
| `faq`           | text      | not null                       |
| `updates`       | text      | not null                       |
| `comments`      | string    | not null                       |
| `community`     | string    | not null                       |
| `about`         | text      | not null                       |
| `category_id`   | integer   | not null, indexed, foreign key |
| `creator_id`    | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

# `Rewards`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `amount`      | integer   | not null                       |
| `title`       | string    | not null                       |
| `desc`        | text      | not null                       |
| `delivery`    | string    | not null                       |
| `shipping`    | string    | not null                       |
| `backers`     | string    | not null                       |
| `project_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |