#### Get all parameters and their values in Parameter Store
```ts
const parameters: AWS.SSM.Parameter[] = await aws().systemsManager()
  .parameters().awsData();
```
#### Get a parameter
```ts
const parameter: AWS.SSM.Parameter = await aws().systemsManager()
  .parameter('parameterName').awsData();
```
#### Get the metadata of a parameter
```ts
const parameter: AWS.SSM.ParameterMetadata = await aws().systemsManager()
  .parameter('parameterName').metaData();
```
#### Get the metadata of all parameters
```ts
const parameter: AWS.SSM.ParameterMetadata[] = await aws().systemsManager()
  .parameters().metaData();
```
#### Create or update a parameter in Parameter Store
```ts
await aws().systemsManager().parameters().put({
  Name: 'parameterName',
  Type: 'String',
  Overwrite: false,
  Value: 'ParameterValue'
});
```
