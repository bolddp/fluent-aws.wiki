#### List all DynamoDb table names
```ts
const tableNames: string[] = await aws().dynamoDb().tables().awsData();
```
#### Describe a table
```ts
const table: AWS.DynamoDB.TableDescription = await aws().dynamoDb()
  .table('tableName').awsData();
```
#### Put, get and delete item in a table
```ts
// Create a ref to the table that can be used for several operations
const table: DynamoDbTable = aws().dynamoDb().table('tableName');

// Put
await table.put({
  hashKey: 'hashKey',
  sortKey: 'sortKey',
  data1: 'data1',
  data2: 'data2'
});

// Get
const item: { [key: string]: any } = await table
  .get({ hashKey: 'hashKey', sortKey: 'sortKey' });

// Delete
await table.delete({ hashKey: 'hashKey', sortKey: 'sortKey' });
```
