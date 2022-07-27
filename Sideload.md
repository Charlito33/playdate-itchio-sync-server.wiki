# Get Sideloads

## GET /sideload/list
### Headers
```Authentication: your128CharsAuthToken```
### Body (raw)
## Response
### Success
```json
{
    "games": [
        {
            "id": "43351",
            "date": "07/11/22",
            "title": "Fishing Simulator",
            "version": "1.1.1"
        },
        {
            "id": "43353",
            "date": "07/11/22",
            "title": "Blocks Premium [Preview]",
            "version": "2.0.0-PREVIEW-2-Premium"
        }
    ]
}
```
### Error
```json
{
    "error": "invalid_auth_token",
    "error_message": "Invalid Authentication token"
}
```
## Notes
- Your token may expire, if you have and error, renew it using /auth
