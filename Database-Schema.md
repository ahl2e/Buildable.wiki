# Users
|column name | column type |  description |
-------------|-------------|--------------|
| Id    |  int        | p_key, not null, indexed        |
| username   |  string     | unique, not null       |
| session token    |  string        | not null, indexed        |
| password digest   |  string     | not null       |
| email    |  string       | unique       |
| created    |  date        | date object        |
* indexed on Id and session token
* has many projects

# Projects
|column name | column type |  description |
-------------|-------------|--------------|
|Id    |  int        | p_key, not null, indexed        |
|user Id    |  int        | f_key, not null, indexed        |
|category Id    |  int        | f_key, optional       |
| title    |  string        | not null        |
| body    |  text        | not null        |
| thumbnail_url_id    |  int        | not null        |
* indexed on id
* belongs to user
* has many steps
* optional category

# Steps
|column name | column type |  description |
-------------|-------------|--------------|
|Id |int |p_key, not null, indexed |
|project id| int |f_key, not null |
|step_heading | string| not null|
* belongs to project
*has many photos

# Photos
|column name | column type |  description |
-------------|-------------|--------------|
| Id    |  int        | p_key, not null, indexed        |
| photo url    |  string       |  not null        |
| step Id    |  int        | f_key, not null       |
* indexed on id
* belongs to step

# Videos
|column name | column type |  description |
-------------|-------------|--------------|
| Id    |  int        | p_key, not null, indexed        |
| video url    |  string       |  not null        |
| user Id    |  int        | f_key, not null       |
* indexed on Id
* belongs to project

# Comments
|column name | column type |  description |
-------------|-------------|--------------|
| Id    |  int        | p_key, not null, indexed        |
| project Id    |  int        | f_key, not null        |
| commentable Id    |  string        | not null       |
| comment body    |  body        | not null    |
*polymorphic for projects or steps

# Category
|column name | column type |  description |
-------------|-------------|--------------|
| category Id    |  int        | p_key, not null, indexed        |
| category title    |  string        | not null, unique       |
| category photo url    |  string        |  not null        |

