## Database setup for `MySQL`

## Navigation
- [Requirements](#requirements)
    - [Manual](#manual)
    - [Automated](#automated)

- [Setup](#setup)
    - [Manual](#manual-1)
    - [Automated (Via `Python` script)](#automated-1)

## Requirements
### Manual
- An accessible `MySQL` Server
    - With root access, or capabilities to create users and databases, give privileges
    - Alternatively, you may use MySQL Server control panel such as `phpmyadmin` to create database
- Dependencies of `PyPosts`, see [requirements](/types/framework#framework-section-page_requirements)

### Automated
- An accessible `MySQL` Server
    - With a created user and a MySQL Database
        - The user must be able to access the MySQL Database, with at least:
            - Create/Read/Write/Remove Tables
            - Create/Read/Write/Remove/Update All Table's Rows
- Dependencies of `PyPosts`, see [requirements](/types/framework#framework-section-page_requirements)

## Setup
### Manual
1. Login to MySQL Server and create a MySQL database
    - If you are using command-line client, execute this command: `CREATE DATABASE post_db;`, you may replace `post_db` with the name you preferred, you can also use `pyposts`
    - **In this guide, we use `pyposts` as example**
2. Select the newly created database `pyposts` using by executing: `USE pyposts;`
3. Create table `posts` by executing (if using command-line client):
```
create table posts ( \
    id int, \
    author int, \
    title TEXT, \
    content LONGTEXT, \
    posted_date DATETIME, \
    last_modified DATETIME, \
    modified tinyint(1)) \
);
```
4. Create table `authors` by executing (if using command-line client):
```
create table authors ( \
id int, \ 
username TEXT, \ 
author TEXT \
);
```
**Warning: Table and Column names must not be changed! Data type of column `content` can be changed but not recommended!**

5. Create a database user with password by executing this command (if using command-line client):
`CREATE USER "{username}"@"{server_hostname}" IDENTIFIED BY "{password}";`
    - where:
        - `{username}` is your preferred MySQL Database username
        - `{password}` is your preferred password for the MySQL Database user
        - `{server_hostname}` is the MySQL Server Hostname, by default we use `localhost`

6. Assign the newly created database privileges to the newly database by executing:
`GRANT ALL PRIVILEGES ON pyposts.* TO "{db_user}"@"{server_hostname}";`
    - Where:
        - `{db_user}` is the username of your newly created database user
        - `{server_hostname}` is the MySQL Server hostname where the newly user stored, it is same as `{server_hostname}` during database user creation
    - You may replace `ALL PRIVILEGES` with other privileges, but make sure it still can write, remove, update, create table's data, see [here](https://kyup.com/tutorials/create-new-user-grant-permissions-mysql/)

7. Now your MySQL Database is ready, go ahead and [test](/types/framework/Testing-MySQL-Database) it.

### Automated
1. Execute the `Python` script called `create_tables.py`
2. The script will give you warning to ask you get ready, press `enter` if you are ready.
3. Provides information according to the prompt, **never give empty values!**
4. If provided values are valid, the script will try establish a connection to the MySQL Server
5. If connection establishment is success, the script will try to create tables within the provided database.
    - If error occurs, the script will terminate and either raise exceptions or errors
    - If error is raised after this output: `Tables created, proceeding to closing connection.`, don't worry **because your database setup (tables creation) has been completed so you don't need to delete the database and re-setup.**
    - But if error is raised before the output specified above, **which means your tables creation process might be incomplete, and you should delete the database and re-setup.**
6. If everything runs fine, it will output `Your MySQL DB is ready!`, which means tables creation is success and database is ready for production/use, after this you may [test](/types/framework/Testing-MySQL-Database) it