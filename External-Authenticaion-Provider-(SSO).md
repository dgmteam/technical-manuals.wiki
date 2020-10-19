This documentation is the guideline for Tenants to implement their Authentication mechanism to integrate with Everlearn authentication system.
In short, Everlearn authentication system was built strictly follow OAuth2 protocol, so this document is to guide tenants to implement OAuth2 protocol.

# 1. Purpose
* For Everlearn to authenticate user via another provider, aka Single Sign On
* For Everlearn to retrieve user information from another provider

# 2. Definition
* Provider: who to provide Identity and authenticate Identity (Tenant authentication system)
* Client: who to use Identity (Everlearn)

# 3. API Endpoints
Tenant should have these endpoints in their system

## 3.1. Authorization endpoint
**Request**
* Method: `GET`
* Query params:
  * `client_id`: the `ID` which was given to Everlearn by Tenant
  * `redirect_uri`: Callback URL from Everlearn if logged in successfully (e.g.: `https://id.everlearn.vn/signin-taekwang`)
  * `state`: State that Everlearn forward to Tenant
  * `response_type=code`

Example:
```http
GET /oauth/authorize?response_type=code
    &scope=
    &client_id=everlearn
    &state=state_value
    &redirect_uri=https%3A%2F%2Fid.everlearn.vn%2Fsignin-taekwang
Host: taekwang-hrm.com 
```

**Response**

* If user has not yet logged in, Tenant should display user's login page, then redirect them back to Everlearn
* If user has already logged in, Tenant should redirect them back to Everlearn
* User should be redirected back to `redirect_uri` together with the following query parameters:
  * `code`
  * `client_id`
  * `state`: return to Everlearn whatever state it forward to tenant in the request
  
Example:
```http
HTTP/1.1 302 Found
Location: https://id.everlearn.vn/signin-taekwang
  ?client_id=everlearn
  &state=state_value
  &code=oFX7Ad5yLaV
```



## 3.2. Token endpoint
Once Everlearn received the `code` from Tenant (after 3.1), Everlearn will call this Token endpoint to retrieve `access_token`

**Request**
- Method: `POST`
- Content Type: `application/x-www-form-urlencoded`
- Params:
  * `code`: Received from 3.1
  * `client_secrect`: the value which was given to Everlearn by Tenant
  * `grant_type=authorization_code`
  * `redirect_uri`: same as 3.1 (e.g.: `https://id.everlearn.vn/signin-taekwang`)

Example:
```http
POST /oauth/token
Content-Type: application/x-www-form-urlencoded
Host: taekwang-hrm.com

client_id=everlearn
&client_secret=very_secure
&grant_type=authorization_code
&redirect_uri=https://id.everlearn.vn/signin-taekwang
&code=oFX7Ad5yLaV
```

**Response**

Provider will validate all the received parameters and return result.

When succeeded:
```
status: 201
content-type: application/json
data: {
  access_token: string
  token_type: string (default as Bearer)
  expires_in: number
}
```

When failed:
```
status: 400
content-type: application/json
data: {
  error: string
}
```


## 3.3. User information endpoint
Everlearn will use this endpoint to retrieve user information

**Request**
- Method: `GET`
- Content-type: `application/json`
- Headers: `Authentication: {token_type} {access_token}`

Example:
```http
GET /oauth/userinfo
Host: taekwang-hrm.com
Authorization: Bearer access_token_received_from_3.2
```

**Response**
Provider will validate the access_token and return requested user's information in the below format

```
{
  sub: string, required
  name: string, optional
  email: string, optional
}
```

# 4. Others
## 4.1. Integrate button in Tenant website
To have a button in Tenant's website to link to Everlearn (without needs of re-log in), Tenant will only need to create a button that link to Everlearn sign-in website. In this example, it will be `https://id.everlearn.vn/signin-taekwang`
