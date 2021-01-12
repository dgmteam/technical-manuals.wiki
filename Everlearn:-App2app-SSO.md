## I. Yêu cầu 
**Open ID provider (OP)** là đơn cung cấp danh tính người dùng, cần cung cấp API sau:

1. User Information endpoint:  
   * Phương thức: GET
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

## II. Thao tác mở app Everlearn từ app thứ 3 (1SEAL)

1. Sử dụng Deeplink: https://l.everlearn.vn/{path}?external-token={1SEAL-token}&provider={1SEAL-authentication-provider}
   * **Trong đó**:
     - `{1SEAL-token}`:  Token để xác thực tài khoản của app 1SEAL
     - `{1SEAL-authentication-provider}`: Tên của Open ID provider
     - `{path}`: Đường dẫn chi tiết tới các page trên App Everlearn

2. Từ App **1SEAL** gọi deeplink ở mục 1.
3. App **Everlearn** sẽ nhận 2 tham số **external-token** và **provider** được cung cấp trên deeplink, sau đó gọi đến API lấy User Information(ở muc I) để lấy thông tin về user và tiến hành loging