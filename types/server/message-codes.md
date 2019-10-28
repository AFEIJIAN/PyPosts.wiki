This contains custom message codes which are defined by ourselves.

**These message codes will update frequently, therefore please be attention to changelog on each release**

Message codes will categorize by number ranges, for example
- 300 - 400, Error codes
- 300 - 310, Post result related errors

## Navigation
- [General(neither success or errors)](#general)
- [Success](#success)
- [Errors](#errors)

## General

## Success
- `100`, `OK`, means request is processed successfully without any problems

## Errors
- `300`, `POST_NOT_FOUND`, which means requested post can't be found
- `301`, `MULTIPLE_RESULT`, which means requested post is found duplicated during processing or same post's information is found on multiple rows
- `310`, `INVALID_VALUE`, which means provided value on a request isn't valid or the provided data doesn't match the required data type.
- `311`, `NOT_ENOUGH_VALUE`, which means provided value doesn't enough to used to search a post, author, or some key's values leaves empty while it is required for processing the request

