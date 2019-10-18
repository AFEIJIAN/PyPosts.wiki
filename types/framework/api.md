# API Reference

## Navigation
- [Class: `PostManager`](#class:-postmanager)
    - [Initialization](#initialization-constructor)
    - Post Reading
        - [`GetPostById`](#getpostbyid)
        - [`GetPostInfoById`](#getpostinfobyid)
    - Post Writing
    - Author Reading
        - [`GetAuthorNameById`](#getauthornamebyid)
    - Author Writing
    - Other
        - [`close`](#close)

# Class: `PostManager`
## Initialization (constructor)

`def __init__(self, mysql_host, mysql_port, mysql_user, mysql_passwd, mysql_db)`
- `mysql_host` = MySQL Server Hostname
- `mysql_port` = MySQL Server Port
- `mysql_user` = MySQL Server Username
- `mysql_passwd` = MySQL Server (Database) User's Password
- `mysql_db` = MySQL Server Database Name