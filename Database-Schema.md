# Users
|column name | column type |  description |
-------------|-------------|--------------|
| user Id    |  int        | p_key, not null, indexed        |
| username   |  string     | unique, not null       |
| session token    |  int        | not null, indexed        |
| password digest   |  string     | not null       |
| email    |  string       | unique       |
| created    |  date        | date object        |
* indexed on user Id and session token
* has many projects

# Projects
|column name | column type |  description |
-------------|-------------|--------------|
| project Id    |  int        | p_key, not null, indexed        |
|user Id    |  int        | f_key, not null, indexed        |
|category Id    |  int        | f_key, optional       |
| title    |  string        | not null        |
| body    |  text        | not null        |
| thumbnail url    |  string        | not null        |
* indexed on project id
* belongs to user
* optional category


# Photos
|column name | column type |  description |
-------------|-------------|--------------|
| photo Id    |  int        | p_key, not null, indexed        |
| photo url    |  string       |  not null        |
| user Id    |  int        | f_key, not null       |
* indexed on photo id
* belongs to project

# Videos
|column name | column type |  description |
-------------|-------------|--------------|
| video Id    |  int        | p_key, not null, indexed        |
| video url    |  string       |  not null        |
| user Id    |  int        | f_key, not null       |
* indexed on video id
* belongs to project

# Comments
|column name | column type |  description |
-------------|-------------|--------------|
| comment Id    |  int        | p_key, not null, indexed        |
| project Id    |  int        | f_key, not null        |
| comment title    |  string        | not null       |
| comment body    |  body        | not null    |

# Category
|column name | column type |  description |
-------------|-------------|--------------|
| category Id    |  int        | p_key, not null, indexed        |
| category title    |  string        | not null, unique       |
| category photo url    |  string        |  not null        |

