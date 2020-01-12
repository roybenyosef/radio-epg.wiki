1. create a user pool, see epg-update-user-pool
2. you need to configure app client (after creating an app with google)
3. after you set the client app settings with a callback url, construct your landing url, mine was:
https://radio-epg.auth.eu-west-1.amazoncognito.com/login?response_type=code&client_id=7q60ntlcnrem1jec8ucaufkt3k&redirect_uri=https://d18ql1y2f2x5um.cloudfront.net/edit_content.html
4. then login with google and get the code (in url)
5. then call to get the tokens (id, access,...) /oauth2/token/grant_type=authorization_code&code=...
6. create API GW with authorizer and send a request withe "Authorization" header=id token
7. now we need to write an actual authorizer.

look at this for python authorizer:
https://github.com/serverless/examples/blob/master/aws-python-auth0-custom-authorizers-api/lambda_handlers.py

This looks promising...
https://blog.codecentric.de/en/2018/04/aws-lambda-authorizer/
