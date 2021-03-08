This is the official documentation for the **fluent-aws** API. Examples are brief but hopefully mostly self-explanatory.

The API's of the different services are available here: [[Auto scaling]] | [[CloudFormation]] | [[Cognito]] | [[DynamoDb]] | [[EC2]] | [[ECS]] | [[KMS]] | [[Route 53]] | [[S3]] | [[SystemsManager]]

## Initialization and configuration
Configure the API, assume a role (usually for dev) and select a profile from the .aws credentials file. Usually only one or two of these steps are necessary in a specific environment, like a Lambda or running on your dev computer
```ts
await aws().region('eu-west-1')
  .profile('my-app')
  .assumeRole('roleArn', 'sessionName');
```

You can also have named instances with separate configurations, for instance if you want to operate on multiple regions simultaneously.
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

### Access to full AWS SDK
If there is some part of the extensive AWS SDK that you need to use, that is not yet implemented in fluent-aws, you can get a handle to the AWS namespace and contruct your own service instances with the provided configuration.
```ts
const dynDb = await aws().region('eu-west-1).sdk((aws, cfg) => new aws.DynamoDB.DocumentClient(cfg));
// dynDb now operating in eu-west-1 (Ireland)
```