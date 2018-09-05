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
# Photos
# Comments

