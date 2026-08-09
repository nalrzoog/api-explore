# CRUD Log

## 1. Create Post
Method: POST  
Status: 201 Created

## 2. Read Post
Method: GET  
Status: 200 OK

## 3. Update Post
Method: PATCH  
Status: 200 OK

## 4. Delete Post
Method: DELETE  
Status: 204 No Content

## 5. Verify Deletion
Method: GET  
Status: 404 Not Found
## Student Registration

First registration:
Status: 201 Created

Second registration:
Status: 409 Conflict

409 Conflict means the username already exists, so the server prevents creating a duplicate student.
