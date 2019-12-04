# API Reference

## Navigation
- [Class: `PostManager`](#class-postmanager)
    - [Initialization](#initialization-constructor)
    - Post Reading
        - [`GetPostById`](#getpostbyid)
        - [`GetPostInfoById`](#getpostinfobyid)
        - [`GetPostByPostedDate`](#getpostbyposteddate)
        - [`GetPostByModifiedDate`](#getpostbymodifieddate)
    - Post Writing
        - [`AddPost`](#addpost)
        - [`AddPostByJSON`](#addpostbyjson)
    - Post Updating
        - [`UpdatePost`](#updatepost)
        - [`UpdatePostByJSON`](#updatepostbyjson)
        - [`UpdatePostInfo`](#updatepostinfo)
    - Post Removal
        - [`RemoveBulkPostById`](#removebulkpostbyid)
        - [`RemovePostById`](#removepostbyid)
    - Author Reading
        - [`GetAuthorNameById`](#getauthornamebyid)
    - Author Writing
    - Other
        - [`close`](#close)

# Class: `PostManager`
## Initialization (constructor)

`def __init__(self, mysql_host, mysql_port, mysql_user, mysql_passwd, mysql_db)`

`mysql_host` = MySQL Server Hostname<br>
`mysql_port` = MySQL Server Port<br>
`mysql_user` = MySQL Server Username<br>
`mysql_passwd` = MySQL Server (Database) User's Password<br>
`mysql_db` = MySQL Server Database Name<br>

Initialize itself.