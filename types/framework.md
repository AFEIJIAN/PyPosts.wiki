# Framework Section Page

## Navigation
- [About Framework](#about_framework)
- [Requirements](#requirements)
- [API Reference](/types/framework/api)

## About Framework
- Framework help you manage posts offline, it is a better alternative to [server](/types/server)
- Posts can be managed by using (calling) [API](types/framework/api)
- Posts Modification can't be done using this framework currently, but it is under development.
- You can also build a backend and use this framework to get posts and forward to frontend.

## Requirements
- Server
    - **Localhosted** MySQL Server (Remote server **does not support** currently)
- Python
    - Python Modules (can be installed via `pip`)
        - `mysql-connector`
    - Python Modules (Built-in)
        - `json`
        - `os`/`os.path`
        - `sys`