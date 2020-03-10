For client (tenant) to query to Everlearn API to retrieve data, first client will need to be authenticated.

Everlearn will provide for each client the following credentials information
- `client_id`: **tenant-a**
- `client_secret`: **ABCDEFGHIJKLMNOP123456**

_The value given here is just for demonstration purpose_




## 1. To retrieve `access_token`
For Tenant to retrieve `access_token` from Everlearn

**Request**
```http
POST https://id.everlearn.vn/connect/token
Content-Type: application/x-www-form-urlencoded
Accept: application/json

grant_type=client_credentials
&client_id=tenant-a
&client_secret=ABCDEFGHIJKLMNOP123456
```

**Response**

Everlearn will validate this `client_id` and `client_secrect` and return result in the below format:

```js
{
  access_token: string
  token_type: Bearer
  expires_in: number (in seconds)
}
```



## 2. Using `access_token` to query Everlearn API

When trying to access Everlearn API, tenant will need to include the retrieved `access_token` in step 1 in ther Authentication header. Thei API request to Everlearn will look like this:

```http
GET /api/<some_api_endpoint>
Authorization: Bearer <access_token>
```
