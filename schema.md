# Database Schema

## users
| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| username      | string        | not null, indexed  |
| email         | string        | not null, indexed, unique |
| password digest| string       | not null |
| session token | string      | not null, indexed, unique |
| playlist_id   | integer      | unique  |
| friend_id   | integer       | unique  |
| created at    | datetime      | not null |
| updated at    | datetime      | not null  |

## songs

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| name          | string        | not null, indexed  |
| album_id      | integer       | not null |

## albums

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| name          | string        | not null, indexed  |
| artist_id      | integer       | not null |

## artists

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| name          | string        | not null, indexed  |

## playlists

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| name          | string        | not null, indexed  |
| creator_id    | integer       | not null |

## playlist songs

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | not null, primary key |
| name          | string        | not null, indexed  |
| playlist_id    | integer       | not null |
| song_id    | integer       | not null |

