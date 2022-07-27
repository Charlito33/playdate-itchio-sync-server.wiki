# Get Auth Token

## POST /auth
### Headers
```Content-Type: application/json```
### Body (raw)
```json
{
    "playdate": {
        "username": "your.playdate@account.email",
        "password": "yourPlaydateAccountPassword"
    },
    "itch": {
        "username": "yourItchUsername",
        "password": "yourItchPassword"
    }
}
```
## Response
### Success
```json
{
    "auth_token": "your128CharsAuthToken"
}
```
### Error
```json
{
    "error": "auth_error",
    "error_message": "Authentication error, please check your credentials"
}
```
## Notes
- **Your username and password are never stored**
- The server authenticate you, then store your session cookies
- **Your data is encrypted** using AES-256-CTR protocol
- **Your token is the key** of your data, it's composed of a Token ID *[32 chars]*, an AES Key *[64 chars]* and a IV *[32 chars]*
- Only the Token ID is stored on the server, **the AES Key and IV are never stored**

# Revoke Auth Token

## POST /auth/revoke
### Headers
```Content-Type: application/json```
### Body (raw)
```json
{
    "token": "your128CharsAuthToken",
    "only_id": false
}
```
or
```json
{
    "token": "theFirst32CharsOfYourAuthToken",
    "only_id": true
}
```
## Response
### Success
```json
{
    "auth_token": "your128CharsAuthToken"
}
```
### Error
```json
{
    "error": "auth_error",
    "error_message": "Authentication error, please check your credentials"
}
```
## Notes
- This delete your session cookies from the database
- Warning, for now, you are not disconnected *(Your session cookies are still valid)*