# Login

`POST {BASE-URL}/api/login`

Permission: -

### Headers

`'Content-Type = 'application/x-www-form-urlencoded'`

### Body

| Name      | Type          
| ------------- |:-------------:|
| email         | string        |
| password      | string        |

### Example response

`
X-Powered-By: Express
set-cookie: authtoken=94fa1d26f36ca52e1631ea65f27ce165ebcf09084fa7db9f71e6bf577036dde0b52408eaa8dfcb5bc929585097a82f6085a13b92a1be4960f9a8ff4c587a1825; Max-Age=90; Path=/; Expires=Sun, 11 Feb 2018 19:48:15 GMT; HttpOnly
Date: Sun, 11 Feb 2018 19:46:45 GMT
Connection: keep-alive
Content-Length: 0
`


***
