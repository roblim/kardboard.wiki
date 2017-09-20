## users

column name | data type | details
---|---|---|
id | integer | not null, primary key
name | string | not null
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

## boards

column name | data type | details
---|---|---|
id | integer | not null, primary key
title | string | not null
user_id | integer | not null, indexed, foreign key
starred | boolean | default: false
created_at | datetime | not null
updated_at | datetime | not null

## lists

column name | data type | details
---|---|---|
id | integer | not null, primary key
title | string | not null
board_id | integer | not null, foreign key, indexed
created_at | datetime | not null
updated_at | datetime | not null

## cards

column name | data type | details
---|---|---|
id | integer | not null, primary key
title | string | not null
description | text | 
due_date | datetime |
list_id | integer | not null, foreign key, indexed
created_at | datetime | not null
updated_at | datetime | not null

## comments

column name | data type | details
---|---|---|
id | integer | not null, primary key
body | text | not null
card_id | integer | not null, foreign key, indexed on card
author_id | integer | not null, foreign key, indexed on author
created_at | datetime | not null
updated_at | datetime | not null

## board_shares

column name | data type | details
---|---|---|
id | integer | not null, primary key
board_id | integer | not null, foreign key, indexed
collaborator_id | integer | not null, foreign key, indexed
starred | boolean | default: false
created_at | datetime | not null
updated_at | datetime | not null