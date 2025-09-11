## Authorize request & response

`curl -H "Content-Type: application/x-www-form-urlencoded" -H "Authorization: Basic WElLMUdYNDI3S1E6UkxZSUxCMlNOWQ==" -X POST "https://example.com/idp/profile/oauth2/devicegrant/authorize" -d "scope=somescope&acr_values=https://some-acr.com"`

The optional oidc acr_values parameter can be used to instruct on how user should be authenticated. There needs to be Shibboleth authentication flow configured with matching value. 

`{"user_code":"2c7785","device_code":"bea82bb44bf1f56d","interval":5,"verification_uri_complete":"https:\/\/example.com\/idp\/profile\/oauth2\/devicegrant\/authenticate?user_code=2c7785","verification_uri":"https:\/\/example.com\/idp\/profile\/oauth2\/devicegrant\/authenticate","expires_in":600}`

## Authorize request & response - User has not authenticated yet.

`curl -H "Content-Type: application/x-www-form-urlencoded" -H "Authorization: Basic WElLMUdYNDI3S1E6UkxZSUxCMlNOWQ==" -X POST "https://example.com/idp/profile/oauth2/devicegrant/token" -d "grant_type=urn:ietf:params:oauth:grant-type:device_code&device_code=bea82bb44bf1f56d"`

`{"error_description":"The authorization request is still pending as the end user hasn't yet completed the user interaction steps","error":"authorization_pending"}`

## Authorize request & response - User has authenticated.

`curl -H "Content-Type: application/x-www-form-urlencoded" -H "Authorization: Basic WElLMUdYNDI3S1E6UkxZSUxCMlNOWQ==" -X POST "https://example.com/idp/profile/oauth2/devicegrant/token" -d "grant_type=urn:ietf:params:oauth:grant-type:device_code&device_code=bea82bb44bf1f56d"`

`{"access_token":"AAdzZWNyZXQxay3BFeqTrQljaM4iIeDvxwbu-Cg6APn9ZLzkM3iSbyqHqJqFzcaFHsf5jVebKn9tuqAXF1r1h6zSntc_eFlO7sJN_NUudrtrjIT3PWsfQaN4g0VBmGZ_2FSd7vyGmPaEiGdj8kSTL4dfLf7zDD9VJaQagl3T_KjAgcjdViZuq__NUMgdxat895ctw6TDeOJA6r2PjHJh_6FBVB-caxhWExx0Xhh6uKBwJdYGdI5OHwp-2L0XsWCKi7mclRzizKR_3m8EK11UGHE_C4pf6RHxLZ2DjpLKXIZDqS48ha6fHXyu2u6ubQBBPEXH6f_8jgHemKZ3NisuSmqPK4aZ1XLf-EbOqm6Sg2_EF2CXoorNFmV6wy-J1zjDUV5rlci1JqA","token_type":"Bearer","expires_in":1705424350816}`