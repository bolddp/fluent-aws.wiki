#### Describe all stacks
```ts
const stacks: AWS.CloudFormation.Stack[]  = await aws().cloudFormation()
  .stacks().awsData();
```

#### Describe one stack
```ts
const stack: AWS.CloudFormation.Stack = await aws().cloudFormation()
  .stack('stackName').awsData();
```

#### Detect drift on a stack
**NOTE!** This operation may take several minutes to complete!
```ts
const driftInfo: AWS.CloudFormation.StackResourceDrift[] = await aws().cloudFormation()
  .stack('stackName').checkDrift();
```
#### List resources of a stack
```ts
const resources: AWS.CloudFormation.StackResourceSummary[] = await aws().cloudFormation()
  .stack(testParams.stackName).resources();
```
#### Get the template of a stack
```ts
const template: string = await aws().cloudFormation()
  .stack(testParams.stackName).template();
```
