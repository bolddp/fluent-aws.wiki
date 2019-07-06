This is the official documentation for the **fluent-aws** API. Examples are brief but hopefully mostly self-explanatory.

## Initialization and configuration
Configure the API, assume a role (usually for dev) and select a profile from the .aws credentials file. Usually only one or two of these steps are necessary in a specific environment, like a Lambda or running on your dev computer
```ts
await aws().configure({
  region: 'eu-west-1'
})
.profile('my-app')
.assumeRole('roleArn');
```

You can also have named instances with separate configurations, for instance if you want to operate on multiple regions simultaneously. NOTE! This only applies to the configuration. Set profiles and assigned roles are shared among the instances.
```ts
const irelandInstances = await aws('ireland').configure({ region: 'eu-west-1' })
  .ec2().instances().awsData();
const frankfurtInstances = await aws('frankfurt').configure({ region: 'eu-central-1' })
  .ec2().instances().awsData();
```
## Common concepts
When you want to end the fluent API call and retrieve the AWS SDK data, you suffix the operation with **.awsData()**. This will return a promise that asynchronously returns the data you requested, for instance to query the tasks in an ECS cluster:
```ts
const tasks: AWS.ECS.Task[] = await aws().ecs()
  .cluster('clusterIdOrArn').tasks().awsData();
```
To obtain an object in the fluent API hiearchy, you end the call with **.resolve()**. You can then perform additional operations on this object, using the same fluent API.
```ts
const cluster: EcsCluster = await aws().ecs().cluster('clusterArn').resolve();
const tasks: AWS.ECS.Task[] = await cluster.tasks().awsData();
const service: AWS.ECS.Service = await cluster.service('serviceName').awsData();
```

## Autoscaling
Get all auto scaling groups
```ts
const asgs: AWS.AutoScaling.AutoScalingGroup[] = await aws().autoScaling()
  .groups().awsData();
```
Get all EC2 instances in an auto scaling group
```ts
const instances: AWS.EC2.Instance[] = await aws().autoScaling()
  .group(testParams.autoScalingGroupName)
  .ec2Instances()
  .awsData();
```

## EC2
Get info about all instances
```ts
const instances: AWS.EC2.Instance[] = await aws().ec2()
  .instances().awsData();
```
Get info about a specific instance
```ts
const instance: AWS.EC2.Instance = await aws().ecs()
  .instance('instanceId').awsData();
```
Get the IAM role of an instance (throws an error if the instance has no role)
```ts
const iamRole: AWS.IAM.Role = await aws().ecs()
  .instance('instanceId').iamRole().awsData();
```

## ECS
Get info about all clusters
```ts
const clusters: AWS.ECS.Cluster[] = await aws().ecs()
  .clusters().awsData();
```
Get info about a specific cluster
```ts
const cluster: AWS.ECS.Cluster = await aws().ecs()
  .cluster('clusterIdOrArn').awsData();
```
Get info about all tasks in a cluster
```ts
const tasks: AWS.ECS.Task[] = await aws().ecs()
  .cluster('clusterIdOrArn').tasks().awsData();
```
Get info about a task in a cluster
```ts
const task: AWS.ECS.Task = await aws().ecs()
  .cluster('clusterIdOrArn').task('taskArnOrId').awsData();
```
Get info the EC2 instance that a task is running on
```ts
const ec2Instance: AWS.EC2.Instance = await aws().ecs()
  .cluster('clusterIdOrArn').task('taskArnOrId').ec2Instance().awsData();
```
Get info about all services in a cluster
```ts
const services: AWS.ECS.Service[] = await aws().ecs()
  .cluster('clusterIdOrArn').services().awsData();
```
Get info about a specific service in a cluster
```ts
const service: AWS.ECS.Service = await aws().ecs()
  .cluster('clusterIdOrArn').service('serviceName').awsData();
```
## IAM
TODO
## Route 53
TODO
## S3
TODO