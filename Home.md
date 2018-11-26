Welcome to the The-app wiki!
This is the very first wiki. Let's start with back-end.
## Account-Service
Supported api -
* POST /register
* POST /login
### /register
sample request

``POST http://localhost:8000/api/account-service/register``
 
``{
    "email": "souvik2@abc.com",
    "password": "2"
 }``

sample response

```
{
   "success": true,
   "user": {
       "_id": "5bfc4d6185d1991d0e1a96a6",
       "email": "souvik2@zopsmart.com",
       "password": "2",
       "__v": 0
   }
}
```

### /login
sample request

``POST http://localhost:8000/api/account-service/login``
 
``{
    "email": "souvik2@abc.com",
    "password": "2"
 }``

sample response

```
{
   "success": true,
   "user": {
       "_id": "5bfc4d6185d1991d0e1a96a6",
       "email": "souvik2@zopsmart.com",
       "password": "2",
       "__v": 0
   }
}
```

