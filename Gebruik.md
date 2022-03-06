# De API gebruiken

## Mogelijke responses:
- Success:
```json
{
  "success": true
}
```
- Error:
```json
{
  "success": false,
  "error": <Error Name>,
  "code": <Error Code>
}
```

## Requests

### Sport toevoegen:
- POST request naar: `/sport/<sportnaam>`
- Responses:
  - Success
  - Error: `sport_already_exists`

### Sporten ophalen:
- GET requst naar `/sports`
- Responses:
  - Success voorbeeld: 
```json
[
  {
    "name": "ping"
  },
  {
    "name": "pong"
  }
]
```

### Sport verwijderen:
- DELETE request naar: `/sport/<sportnaam>`
- Responses:
  - Success
  - Error: `sport_does_not_exist`
