# Server API Reference

## Navigation
- For backend access
    - [`/manage`](#manage)
- For user access
    - [`/posts`](#posts)
- [Errors](#errors)

## `/manage`
- Methods supported: `POST`
- Support request headers: `application/x-www-form-urlencoded`
- Keys:
    - `action`
    - `post_id` (only for some `action`)
    - `type` (only for some `action`)
    - `content`

###### `action`
- Contain action you want to do with the post according to the `post_id`
- **Cannot be empty**
- Supported values are:
    - `read`
        - Used to read/get a post
        - Post will be returned in JSON string which contains post's information

    - `write`
        - Used to save a post
        - `content` must not be empty and *it must be a `JSON` string***
        - A post id will be returned upon completion, otherwise it must be an error

    - `rm`
        - Used to remove a post
        - `post_id` must not be empty otherwise an error code will be returned
        - If post can't be found, an error code will be returned
        - `post_id` must be a string, even though it is a value
        - If deletion is successful, `1` (OK) will be returned, otherwise it must be an [error](#errors)

    - `update`
        - Used to update a post
        - **Each request only can update a post's information**
        - `post_id`, `content` and `type` must be a string and **must not empty**
        - If update is successful, `1` (OK) will be returned, otherwise it must be an [error](#errors)

###### `post_id`
- Contain **post id or post string id** which is used to make reference of a post
- Value must be in string, even though if the value is a post's id which is `int`
- It can be omitted according to the value of `action` contain, see [`action`](#action)

###### `type`
- Contain type name of post's information
- Supported values are:
    - `title`, the post's title
    - `content`, the post's content
    - `author`, the post's author (it's `id`)
    - `post_id`, **only post's string ID is accepted**

###### `content`
- Contain value of the according to the type of post's information
- If value `action` is `write`, value must be in `JSON` string

## `/posts`
- Methods supported: `POST`
- Supported request headers: `application/x-www-form-urlencoded`

## Errors
- In case an error, an error code will be returned
- Please refer [here](/types/server/message-codes) for more details