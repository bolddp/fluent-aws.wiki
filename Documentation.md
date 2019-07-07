This is the official documentation for the **fluent-aws** API. Examples are brief but hopefully mostly self-explanatory.

The API's of the different services are available here: [[Auto scaling]] | [[EC2]] | [[ECS]] | [[Route 53]] | [[S3]]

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