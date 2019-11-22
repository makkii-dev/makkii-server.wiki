Use Spring Security OAuth2 to implement api access control.

### Unrestricted apis
* /oauth/**
* /pokket/**
* /token/aion
* /token/aion/search
* /token/eth/search
* /token/eth/popular
* /token/eth/token_name
* /token/eth/img

TODO: we might permit more apis for app upgrade.

### OAuth
* 1 resource server: resource-id=makkii
* 2 clients and 1 user is initialized.
    - makkii is client for makkii wallet. access token expiration time is 30 days
    - dashboard is client for dashboard website. access token expiration time is 10 day, refresh token expiration time is 90 days.
    - admin user
```
{
	"clientId" : "makkii",
	"resourceIds" : ["makkii"],
	"clientSecret" : "",
	"scope" : ["makkii"],
	"authorizedGrantTypes" : ["client_credentials"],
	"webServerRedirectUri" : [ ],
	"authoritiesSet" : ["ROLE_MAKKII"],
	"accessTokenValidity" : 30 * 24 * 60 * 60,
	"autoapprove" : ["true"]
}
{
	"clientId" : "dashboard",
	"resourceIds" : ["makkii"],
	"clientSecret" : "",
	"scope" : ["dashboard"],
	"authorizedGrantTypes" : ["password","refresh_token"],
	"webServerRedirectUri" : [ ],
	"authoritiesSet" : [ ],
	"accessTokenValidity" : 10 * 24 * 60 * 60,
	"refreshTokenValidity" : 90 * 24 * 60 * 60,
	"autoapprove" : ["true"]
}
{
	"username" : "admin",
	"password" : "",
	"roles" : [{"name" : "ROLE_ADMIN"}],
}
```

### Authentication Api Usage
#### client_credentials
request

```http://host:port/oauth/token?grant_type=client_credentials&client_id=makkii&client_secret=<client_secret>```

response
```
{
  "access_token":"4c7004c2-666f-4dd5-b3a0-bb1b06b10ea1",
  "expires_in":262,
  "scope":"makkii"
}
```

#### password
request

```http://host:port/oauth/token?grant_type=password&client_id=dashboard&client_secret=&username=admin&password=```

response
```
{
  "access_token":"4c7004c2-666f-4dd5-b3a0-bb1b06b10ea1",
  "token_type":"bearer",
  "refresh_token":"638f9299-43f0-40ea-8603-be1719a71318",
  "expires_in":262,
  "scope":"dashboard"
}
```

#### request resources call
add authorization header in each call:
```
Authorization: Bearer 4c7004c2-666f-4dd5-b3a0-bb1b06b10ea1
```