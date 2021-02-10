> Version 0.1.21041.1 \
> Created by [famaniel](https://github.com/famaniel) \
> Last modified by [famaniel](https://github.com/famaniel)

## Schema
Describes the database schema used to store persistent information about the
users.

## Person

The key data point in the schema is the person. A person is anyone who is
registered in the system. 

| Column Name     | Type          | Parameters           | Comment             |
| --------------- | ------------- | -------------------- | ------------------- |
| rowid           | INTEGER       | PRIMARY KEY, UNIQUE  | Autocreated in SQLite |
| created_on      | TEXT          | NOT NULL             | the creation date   |
| description     | TEXT          |                      | the user's self description |
| email           | TEXT          | UNIQUE, INDEX        | user's email address|
| last_modified_on| TEXT          | NOT NULL             | the date of the last modification |
| nickname        | TEXT          |                      | Chosen user name    |
| password_hash   | TEXT          |                      | the hashed password |
| pronoun         | TEXT          |                      | Selected pronoun    |
| random_id       | TEXT          | INDEX                | A guid used in links|
| role            | INTEGER       | NOT NULL             | The user's role 0 = none; 1 = mentee; 2 = mentor |


## Tag

The *Tag* table stores unique tags, that a person can use to define keywords
that mark their interests. 

| Column Name     | Type          | Parameters           | Comment             |
| --------------- | ------------- | -------------------- | ------------------- |
| rowid           | INTEGER       | PRIMARY KEY, UNIQUE  | Autocreated in SQLite |
| created_on      | TEXT          | NOT NULL             | Date of creation    |
| last_modified_on| TEXT          | NOT NULL             | Last modified date  |
| name            | TEXT          | UNIQUE               | A tag for short info|

## PersonTag
Connects a tag and a person

| Column Name     | Type          | Parameters           | Comment             |
| --------------- | ------------- | -------------------- | ------------------- |
| rowid           | INTEGER       | PRIMARY KEY, UNIQUE  | Autocreated in SQLite |
| created_on      | TEXT          | NOT NULL             | Date of creation    |
| last_modified_on| TEXT          | NOT NULL             | Last modified date  |
| person_id       | INTEGER       | FOREIGN KEY          | foreign key to Person |
| tag_id          | INTEGER       | FOREIGN KEY          | foreign key to Tag    |


## Status

Allows a status history for the status a person went through.

| Column Name     | Type          | Parameters           | Comment             |
| --------------- | ------------- | -------------------- | ------------------- |
| rowid           | INTEGER       | PRIMARY KEY, UNIQUE  | Autocreated in SQLite |
| created_on      | TEXT          | NOT NULL, INDEX      | Date of creation    |
| last_modified_on| TEXT          | NOT NULL             | Last modified date  |
| person_id       | INTEGER       | FOREIGN KEY          | Foreign Key to Person |
| status          | INTEGER       | INDEX                | The current status value |

## Verification code

Stores the verification code

| Column Name     | Type          | Parameters           | Comment             |
| --------------- | ------------- | -------------------- | ------------------- |
| rowid           | INTEGER       | PRIMARY KEY, UNIQUE  | Autocreated in SQLite |
| created_on      | TEXT          | NOT NULL, INDEX      | Date of creation    |
| last_modified_on| TEXT          | NOT NULL             | Last modified date  |
| person_id       | INTEGER       | FOREIGN KEY, UNIQUE  | foreign key to person |
| verification_token | TEXT       | UNIQUE, INDEX        | guid for verification |

