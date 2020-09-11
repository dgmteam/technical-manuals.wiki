## Yêu cầu 
**Open ID provider (OP)** là đơn cung cấp danh tính người dùng, cần cung cấp API sau:

1. User Information endpoint:  
   * phương thức: GET
   * Authorize: Bearer token
   * Response: `application/json`, bao gồm các thông tin sau:
       - `sub`: ID của người dùng
       - `first_name`:
       - `last_name`: 
       - `email`

    **Ví dụ:**
```
GET /connect/token`, 
Authorization: Bearer abcXzy
Accept: application/json

###
{
    "sub": "user-123",
    "first_name": "John",
    "last_name": "Doe",
    "email:: "john@doe-corp.com"
}
```

## Thao tác lấy access token của Everlearn

Everlearn cung cấp token endpoint cho phép lấy token theo nhiều phương thức. Để thực hiện exchange token flow, app request token endpoint với grant type là exchange_token. API này trả về kết quả là json object

### Request

```
POST https://id.everlearn.vn/connect/token?tenant=tenant-123
Content-Type: application/x-www-form-urlencoded

grant_type=exchange_token
token=abcXzy
scope=everlearn openid
```

### Success response

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
Pragma: no-cache

{
   "access_token": "SlAV32hkKG",
   "token_type": "Bearer",
   "expires_in": 3600,
}
```

### Error response

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
Cache-Control: no-store
Pragma: no-cache

{
   "error": "invalid_request",
   "error_description": ""
}
```


