Use Spring Security OAuth2 to implement api access control.

Below apis don't require oauth2 authentication and authorization:
* /oauth/**
* /pokket/**
* /token/aion
* /token/aion/search
* /token/eth/search
* /token/eth/popular
* /token/eth/token_name
* /token/eth/img


All server resources are in one resource server whose resource id is 'makkii'. No scopes are divided in this resource.


Two mongodb collections are related:
* oAuthClientDetails: store oauth client.
* user: store user.

Two client and one user is initialized in mongodb:
```
{
	"clientId" : "makkii",
	"resourceIds" : ["makkii"],
	"clientSecret" : "",
	"scope" : ["makkii"],
	"authorizedGrantTypes" : ["client_credentials","refresh_token"],
	"webServerRedirectUri" : [ ],
	"authoritiesSet" : ["ROLE_MAKKII"],
	"accessTokenValidity" : 100000000,
	"refreshTokenValidity" : 100000000,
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
	"accessTokenValidity" : 100000000,
	"refreshTokenValidity" : 100000000,
	"autoapprove" : ["true"]
}
{
	"username" : "admin",
	"password" : "",
	"roles" : [{"name" : "ROLE_ADMIN"}],
}
```
* makkii client is for makkii wallet
* dashboard client is for dashboard website


 

