#### Get info about all instances
```ts
const instances: AWS.EC2.Instance[] = await aws().ec2()
  .instances().awsData();
```
#### Get info about a specific instance
```ts
const instance: AWS.EC2.Instance = await aws().ecs()
  .instance('instanceId').awsData();
```
#### Get the IAM role of an instance (throws an error if the instance has no role)
```ts
const iamRole: AWS.IAM.Role = await aws().ecs()
  .instance('instanceId').iamRole().awsData();
```
