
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

### Considerations

- Amazon Cognito supports Authentication(Userpool) & Authorization(Identitypool), but its Authorization only works for AWS resources (Not Application level Authorization)
 -> To prevent AWS resources access control, Not using Cognito.

