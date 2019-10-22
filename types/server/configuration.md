This page shows how you can generate or modify a configuration which is required by server.

## Navigation
- [About Configuration](#about-configuration)
- [Generate](#generate)
- [Modify](#modify)

## About Configuration
- PyPosts Server use `JSON` to store configurations for easier reading.
- MySQL Server host's information also stores inside this configuration file
    - Therefore **make sure others can't view and acquire your configuration file**, these can be setup by setting permissions

## Generate
- PyPosts included a `Python` script for easier configuration generating, it is called `confgen.py`
- The `confgen.py` is an interactive configuration generator.
- Once configuration file has been generated, it will be saved on another directory which will not be the folder where server looks for configuration files

## Modify
- Exist configuration can be modified by accessing to the control panel, see [here](/types/server/features-guide/control-panel)
- After modifications, the server needs to be restarted