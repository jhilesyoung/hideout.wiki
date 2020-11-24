# Postgres Database Schema

## `users`

|column name| data type|details
------------|----------|-------
id|integer| primary key
username|string|not null, indexed, unique
email|string|not null, indexed, unique
password_digest|string|not null, indexed, unique
session_token|string|not null, indexed, unique
created_at|datetime|not null
updated_at|datetime|not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `servers`

|column name| data type|details
------------|----------|-------
id|integer| primary key
title|string|not null, unique
category_id|integer|not null, unique
channel_id|string|not null, indexed, unique
created_at|datetime|not null
updated_at|datetime|not null

* `author_id` references `users`
* `channel_id` references `channels`


## `channels`

|column name| data type|details
------------|----------|-------
id|integer| primary key
server_id|string|not null
title|string|not null, indexed, unique
author_id|string|not null, indexed, unique
created_at|datetime|not null
updated_at|datetime|not null

* `server_id` references `servers`
* `author_id` references `users`

## `channelMessages`

|column name| data type|details
------------|----------|-------
id|integer| primary key
server_id|string|not null
author_id|string|not null, indexed, unique
created_at|datetime|not null
updated_at|datetime|not null

* `server_id` references `servers`
* `author_id` references `users`



