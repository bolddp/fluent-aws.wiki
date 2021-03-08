# Version 0.14.0
* BREAKING CHANGE: aws().configure({ region: 'us-east-1' }) replaced by aws().region('us-east-1')
* fixes to handling of multiple simultaneous named aws() instances

# Verson 0.13.0
* removed node dependency

# Version 0.12.0
* aws().assumeRoles() - assume multiple roles in succession

# Version 0.11.0
* cognito().userPool().user().listGroups()
* fixed bug regarding paged DynamoDb queries
* set ACL for S3Object.writeObject()

# Version 0.9.0
* cognito().user().awsData()

# Version 0.8.0
* cognito().userPool().user().addToGroup()
* cognito().userPool().user().removeFromGroup()
* cognito().userPool().user().globalSignOut()
* cognito().userPool().user().delete()

# Version 0.7.0
* cognito().userPool().requestForgotPasswordCode()
* cognito().userPool().setNewUserPassword()

# Version 0.6.0
* sns().topic().publishJson()
* cognito().userPool().signup()
* cognito().userPool().login()
* cognito().userPool().refresh()

# Version 0.5.0
* aws().sdk()
* dynamoDb().query()
* dynamoDb().queryByIndex()
* s3Object().exists()
* s3Object().signedGetUrl()
* s3Object().signedPutUrl()

# Version 0.4.0
* cloudFormation().stacks().awsData()
* cloudFormation().stack(..).awsData()
* cloudFormation().stack(..).resources()
* cloudFormation().stack(..).template()
* cloudFormation().stack(..).checkDrift()
* kms().aliases()
* kms().alias(..).key()
* kms().keys().awsData()
* kms().key(..).awsData()
* systemsManager().parameters().awsData()
* systemsManager().parameters().metaData()
* systemsManager().parameters().put(..)
* systemsManager().parameter(..).awsData()
* systemsManager().parameter(..).metaData()
* increased test coverage