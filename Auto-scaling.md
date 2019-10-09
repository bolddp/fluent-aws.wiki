#### Get all auto scaling groups
```ts
const asgs: AWS.AutoScaling.AutoScalingGroup[] = await aws().autoScaling()
  .groups().awsData();
```
#### Get all EC2 instances in an auto scaling group
```ts
const instances: AWS.EC2.Instance[] = await aws().autoScaling()
  .group('autoScalingGroupName')
  .ec2Instances()
  .awsData();
```
