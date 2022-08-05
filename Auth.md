
### Workflow

![authflow](https://d26rx9t37cawwe.cloudfront.net/authflow.png)

1. Users login via IDP.

2. Every users can modify their pages (Admin) & publish services. (Users have authorities to do some of works)

3. Admin account can only do restricted actions (Service Admin)

### Mechanism

1. Make IDP based login (Google, Facebook, Amazon)

2. After OIDC Connect (Authentication), It is required to "Authorize" from service layer

3. 

### Considerations

- Amazon Cognito supports Authentication(Userpool) & Authorization(Identitypool), but its Authorization only works for AWS resources (Not Application level Authorization)

- Use OIDC and implement OAuth by myself.

