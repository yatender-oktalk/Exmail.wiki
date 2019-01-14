### Create new email

### POST localhost:4000/api/messages/new
body ->
```
{
  "body": "hi I am posting this as a postman user new mail",
  "subject": "postman testing",
  "sender": "yatender@outlook.com",
  "attachments": [],
  "type": "new",
  "cc": [{"email": "yatender@outlook.com", "name": "yatender"}],
  "bcc": [{"email": "jeet@gmail.com", "name": "yatender"}],
  "receiver": [{"email": "yatender@getvokal.com"}]
}
```

### Reply
### include thread id and the email you want to give reply to

POST localhost:4000/api/messages/new
```
{
  "body": "hi I am posting this as a postman user new mail",
  "subject": "postman testing",
  "sender": "yatender@outlook.com",
  "attachments": [],
  "parent_id": 34,
  "type": "reply",
  "thread_id": "07114864-4ddf-40e2-adf1-3acf6122207e",
  "cc": [{"email": "yatender@outlook.com", "name": "yatender"}],
  "bcc": [{"email": "jeet@gmail.com", "name": "yatender"}],
  "receiver": [{"email": "yatender@getvokal.com"}]
}
```

## user threads based on folder
### GET localhost:4000/api/users/:user_id/threads?current_folder=inbox

## user thread data
### GET localhost:4000/api/users/:user_id/threads/07114864-4ddf-40e2-adf1-3acf6122207e

## mark thread read
### PUT localhost:4000/api/users/:user_id/threads/e9144847-66f1-45ec-a0ea-75b50b2f392a/read

## move thread to another folder like 'trash', 'starred', 'promotions' etc
### PUT localhost:4000/api/users/:user_id/threads/e9144847-66f1-45ec-a0ea-75b50b2f392a/move?folder=starred

## delete thread
### DELETE localhost:4000/api/users/:user_id/threads/e9144847-66f1-45ec-a0ea-75b50b2f392a


