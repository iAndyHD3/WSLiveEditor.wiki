When an action is performed, the server returns a status by default. it can be success:
```json
{
  "status": "successful"
}
```
or error:
```json
{
  "status": "error",
  "message": "action type not found"
}
```