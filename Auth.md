
### App Usage

1. Users login via IDP.

2. Every users can modify their pages (Admin) & publish services. (Users have authorities to do some of works)

3. Admin account can only do restricted actions (Service Admin)

### Workflow & Design

![authflow](https://d26rx9t37cawwe.cloudfront.net/authflow.png)

1. Make IDP based login (Google, Facebook, Amazon)

2. After OIDC Connect (Authentication), It is required to "Authorize" from service layer.
- Login from Service Provider and Redirect to Backend callback API. (Authentication)
- Callback API generates Access Token for Service. (Authorization)
- Client stores Access Token and use it for every API requests.

3. TVM should implement refresh for Token Refresh.

### Access Token & Refresh Token Workflow

1. Use Access Token in Session Storage for authorization.

2. Use Refresh Token in Cookie for verification & Access Token Refresh.

3. Refresh Token is managed by Server database, and use it for refreshing Access Token.

### UserContextHolder

1. Do User Authorization inside of AuthorizationInterceptor (Spring Interceptor)

2. In AUthorizationInterceptor, verify request client with its JWT header(Authorization Header) and Token Cookie

3. After verification success, store user information into SecurityContextHolder (ThreadLocal feature of Spring Security)

4. Use user auth information from SecurityContextHolder in UserService

5. If authorization / verification failed, it returns client to re-login / send /refresh API.

Please refer to the issue : https://github.com/jinspark-lab/jinspark-lab/issues/42


### Considerations

- Amazon Cognito supports Authentication(Userpool) & Authorization(Identitypool), but its Authorization only works for AWS resources (Not Application level Authorization)
 -> To prevent AWS resources access control, Not using Cognito.


### Related

- https://github.com/jinspark-lab/jinspark-lab/issues/38


