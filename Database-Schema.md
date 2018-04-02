# **Food Help Schema**

## **users**

| **column name** | **data type** | **details** |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| profile_picture_url | string | not null |
| city | string | not null |
| state | string | not null |

## **businesses**

| **column name** | **data type** | **details** |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| latitude | precision | not null |
| longitude | precision | not null |

## **review**

| **column name** | **data type** | **details** |
| --- | --- | --- |
| id | integer | not null, primary key |
| user | integer | not null, foreign key |
| business | integer | not null, foreign key |
| rating | real | not null |
| review | text | not null |