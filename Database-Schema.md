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
| title    |  string        | not null        |
| body    |  text        | not null        |
| thumbnail url    |  string        | not null        |
* indexed on project id
* belongs to user


# Photos
# Comments

