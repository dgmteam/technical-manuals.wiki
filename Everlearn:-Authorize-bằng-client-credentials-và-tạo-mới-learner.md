## Authorize bằng client credentials

### Mục đích:

Cấp quyền cho **backend server** của bên thứ 3 được gọi API của everlearn

### Điều kiện:

Đối tác được cung cấp các thông tin sau:

```
client_id: mã client
client_secret: mã bí mật
```

### Thực hiện:

```http
POST /connect/token
Host id.everlearn.vn
Protocol: https
Content-Type: application/x-www-form-urlencoded

grant_type:tenant_client
client_id:dgm-qPAgsrjKY
client_secret:NGI1MWQyYjlkMzlmNGEzMWJmODkyMjk3ZDg1M2IxMzc=
```

**Tham số**
- grant_type: bắt buộc, giá trị `tenant_client`
- client_id: mã khách hàng được cấp
- client_secret: mã bí mật được cấp

**Kết quả nếu thành công**
```json
{
  "access_token": "eyJhbGciOiJSUz",
  "expires_in": 3600,
  "token_type": "Bearer",
  "refresh_token": "137a4990c1fc14e931edfa554a7a2fb8e03ec1e025ed0189cb17bbbe2ae0b648",
  "scope": "abx xxx"
}
```

**Kết quả nếu thất bại**
```json
{
  "error": "invalid_client",
  "error_description": "client_not_allowed"
}
```

## Tạo mới learner

API này cho phép tạo mới nhiều học viên, kèm mã ID được cung cấp bởi hệ thống của bên thứ 3

```http
POST /api/v1/everlearn/external/learners/addExternalLearners
Host: api.everlearn.vn
Protocol: https
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1N

{
  "learners": [
    {
      "email": "user1@op.com",
      "firstName": "User",
      "lastName": "Mot",
      "oAuthProviderKey": "bb40b222-4ddc-46ec-92c1-10a33b464cff",
      "isActive": true
    }
  ]
}

```

**Các tham số:**
- email
- firstName
- lastName
- oAuthProviderKey: ID của người dùng trong hệ thống của bên thứ 3. ID này sẽ được dùng để người dùng có thể đăng nhập bằng OpenId
- isActive: có kích hoạt tài khoản ngay khi tạo hay để sau

**Kết quả**:
API trả về danh sách mã học viên tương ứng được tạo ra tại Everlearn

```json
{
    "learners": [
        {
            "id": "f87d9e78-a024-4832-84bb-6101e801fc63"
        }
    ]
}
```