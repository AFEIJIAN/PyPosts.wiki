This page shows how you can test your newly created MySQL Database before using for production.

## Navigation
- [Requirements](#requirements)
- [Testing](#testing)
    - [Manual](#testing_manual)
    - [Automated](#testing_automated)

## Requirements
- See [requirements](/types/framework#framework-section-page_requirements)

## Testing
- We provides two ways to perform testing, which are
    - Manual, for advanced users/programmers
    - Automated, for non-advanced users

### Manual
- Only test manually if you know how to use `PyPosts` framework
- You may test using `Python` interpreter, or writing a testing script
    - Regarding the testing script, you may refer our automated test script which are under `test` directory of the root repository

### Automated
- Automated testing can performed by running a `Python` script
    - This script originally was designed to be used during development
    - It is located under directory `test`
        - For post reading test, it is called `read_post.py`
        - For post writing test, it is called `write_post.py`
        - For post update test, it is called `update_post.py`
        - For post removal test, it is called `remove_post.py`

**Warning: Do not try to `import` the script, they are not designed to be imported**