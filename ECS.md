#### Get info about all clusters
```ts
const clusters: AWS.ECS.Cluster[] = await aws().ecs()
  .clusters().awsData();
```
#### Get info about a specific cluster
```ts
const cluster: AWS.ECS.Cluster = await aws().ecs()
  .cluster('clusterIdOrArn').awsData();
```
#### Get info about all tasks in a cluster
```ts
const tasks: AWS.ECS.Task[] = await aws().ecs()
  .cluster('clusterIdOrArn').tasks().awsData();
```
#### Get info about a task in a cluster
```ts
const task: AWS.ECS.Task = await aws().ecs()
  .cluster('clusterIdOrArn').task('taskArnOrId').awsData();
```
#### Get info about the EC2 instance that a task is running on
```ts
const ec2Instance: AWS.EC2.Instance = await aws().ecs()
  .cluster('clusterIdOrArn').task('taskArnOrId').ec2Instance().awsData();
```
#### Get info about all services in a cluster
```ts
const services: AWS.ECS.Service[] = await aws().ecs()
  .cluster('clusterIdOrArn').services().awsData();
```
#### Get info about a specific service in a cluster
```ts
const service: AWS.ECS.Service = await aws().ecs()
  .cluster('clusterIdOrArn').service('serviceName').awsData();
```