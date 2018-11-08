# Database Schema

## users
| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| username      | string        | not null, indexed  |
| email         | string        | not null, indexed, unique |
| password digest| string       | not null |
| session token | string      | not null, indexed, unique |
| created at    | datetime      | not null |
| updated at    | datetime      | not null  |

## songs

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| title          | string        | not null, indexed  |
| album_id      | integer       | not null |
| created at    | datetime      | not null |
| updated at    | datetime      | not null  |

## albums

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| title          | string       | not null, indexed  |
| year          | integer       |   |
| genre         | string        |   |
| artist_id     | integer       | not null |
| created at    | datetime      | not null |
| updated at    | datetime      | not null |

## artists

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| name          | string        | not null, indexed  |
| created at    | datetime      | not null |
| updated at    | datetime      | not null |

## playlists

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| title          | string        | not null, indexed  |
| creator_id    | integer       | not null |
| created at    | datetime      | not null |
| updated at    | datetime      | not null |

## playlist songs

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| playlist_id   | integer       | not null |
| song_id       | integer       | not null |
| created at    | datetime      | not null |
| updated at    | datetime      | not null |

## playlist followers

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| playlist_id   | integer       | not null |
| follower_id   | integer       | not null |
| created at    | datetime      | not null |
| updated at    | datetime      | not null |


## Friends

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| user_id       | string        | not null, indexed  |
| friend_id     | integer       | not null |
| created at    | datetime      | not null |
| updated at    | datetime      | not null |
