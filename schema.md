# Database Schema

## users 
| Column Name   | Data Type    | Details  |
| ------------- |:-------------:| -----|
| id            | integer     | not null, primary key |
| username      | string      |   not null, indexed, unique |
| email         | string      |    not null |
|img_url        | string |not null
| password_digest | string      |    not null |
| session_token   | string      |    not null, indexed, unique |
|created_at |datetime|not null|
|updated_at |datetime|not null|

## photos

| Column Name   | Data Type    | Details  |
| ------------- |:-------------:| -----|
| id            | integer     | not null, primary key |
| image_url     | string      |   not null |
| owner_id      | integer     |    not null, foreign key (references users), indexed|
|title          | string |not null |
| description | string      |     |
|created_at |datetime|not null|
|updated_at |datetime|not null|

## albums

| Column Name   | Data Type    | Details  |
| ------------- |:-------------:| -----|
| id            | integer     | not null, primary key |
| owner_id      | integer     |    not null, foreign key (references users), indexed|
|title          | string |not null |
| description | string      |     |
|created_at |datetime|not null|
|updated_at |datetime|not null|

## album_photos

| Column Name   | Data Type    | Details  |
| ------------- |:-------------:| -----|
| id            | integer     | not null, primary key |
| album_id      | integer     |    not null, foreign key (references album), indexed|
|photo_id       | integer |not null, foreign key (references photos), indexed |
| description | string      |     |
|created_at |datetime|not null|
|updated_at |datetime|not null|

## comments 

 Column Name   | Data Type    | Details  |
| ------------- |:-------------:| -----|
| id            | integer     | not null, primary key |
|body |text|not null|
| author_id      | integer     |    not null, foreign key (references users), indexed|
|photo_id        | integer |not null, foreign key (references photos), indexed |
|created_at |datetime|not null|
|updated_at |datetime|not null|

## tags 

Column Name   | Data Type    | Details  |
| ------------- |:-------------:| -----|
| id            | integer     | not null, primary key |
|tag_name |string|not null|
|created_at |datetime|not null|
|updated_at |datetime|not null|

## tagging 

Column Name   | Data Type    | Details  |
| ------------- |:-------------:| -----|
| id            | integer     | not null, primary key |
|tag_id |integer|not null, foreign key (references tags), indexed|
|photo_id |integer|not null, foreign key (references photos), indexed|
|created_at |datetime|not null|
|updated_at |datetime|not null|

