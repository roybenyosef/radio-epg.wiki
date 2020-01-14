1. create a user pool, see epg-update-user-pool
2. you need to configure app client (after creating an app with google)
3. after you set the client app settings with a callback url, construct your landing url, mine was:
https://radio-epg.auth.eu-west-1.amazoncognito.com/login?response_type=code&client_id=7q60ntlcnrem1jec8ucaufkt3k&redirect_uri=https://d18ql1y2f2x5um.cloudfront.net/edit_content.html
4. then login with google and get the code (in url)
5. then call to get the tokens (id, access,...) /oauth2/token/grant_type=authorization_code&code=...
6. create API GW with authorizer and send a request withe "Authorization" header=id token
7. now we will pass the interesting (email) values from the token to the lambda - in API GW resources, integration requests, mapping. select 'When there are no templates defined (recommended)', then set the mapping for application/json to this:
```{
   "context" : {
		"email" : "$context.authorizer.claims.email"
	}
}```
if you want other data, to the API GW, authorizers, click on your autho. and test with (pass id token for header) it will give you the list of params you can pass to the lambda.

https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html
https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html#cognito-user-pools-social-idp-step-3
https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html
https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-use-lambda-authorizer.html#api-gateway-lambda-authorizer-create