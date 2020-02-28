#### Describe a user pool
```ts
const pool = await aws().cognito().userPool({
  poolId: testParams.cognitoPoolId,
  clientId: testParams.cognitoClientId
}).awsData();
```

#### Signup a user
```ts
const result: ISignupResult = await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
}).signup({
  userName: 'test@example.com',
  password: 'APassword123',
  attributes: {
    email: 'test@example.com',
    givenName: 'Testing',
    familyName: 'McTester',
    custom: {
      'auth_provider': 'Cognito'
    }
  }
});
```
#### Login a user
```ts
const userSession: CognitoUserSession = await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
})
  .user('test@example.com')
  .login('password');
```
#### Refresh user session
```ts
const userSession: CognitoUserSession = await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
})
  .user('test@example.com')
  .refresh('cognito.refresh.token');
```
#### Request an email with a "Forgot password" code
```ts
await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
}).requestForgotPasswordCode('test@example.com');
```
#### Set a new password with the "Forgot password" code
```ts
await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
}).setNewUserPassword('test@example.com', 'verificationCode', 'newPassword');
```
#### Add a Cognito user to a user group
```ts
await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
})
  .user('test@example.com')
  .addToGroup('groupName');
```
#### Remove a Cognito user from a user group
```ts
await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
})
  .user('test@example.com')
  .removeFromGroup('groupName');
```
#### Global signout of a user
```ts
await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
})
  .user('test@example.com')
  .globalSignOut();
```
#### Delete a user from Cognito
```ts
await aws().cognito().userPool({
  poolId: 'poolId',
  clientId: 'clientId'
})
  .user('test@example.com')
  .delete();
```