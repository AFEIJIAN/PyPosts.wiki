# Server Section Page

## Navigation
- [About Server](#about-server)
- [Requirements](#requirements)
- [Setup](#setup)
- [API Reference](/types/server/api)

## About Server
- Server is built for someone for who don't know how to use [`framework`](/types/framework), especially when they are not `Python` developers
- Server lets user manage and read post by sending request to the server
- Server can be deployed by executing `Python` script

## Requirements
- `Python` modules
    - Built-in
        - `json`
        - `wsgiref`
    - External Libraries (Can be obtained through `pip`)
        - `mysql-connector`
        - `pyramid`
- An accessible MySQL with a database and it's user

## Setup
### Database setup
A database is needed which is used for storing post contents, see [here](/types/framework/Database-Setup-For-MySQL) about how setup it

### Server Configuration
Server needs to be configured before deploy it, see [here](/types/server/configuration) about how to generate a configuration

### Server Deployment
Server can be deployed in many ways, see [here](/types/server/deploy)