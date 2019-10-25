## Healthchecks

#### Get info about all health checks in your AWS account
```ts
const healthchecks: AWS.Route53.HealthCheck[] = await aws().route53()
  .healthChecks().awsData();
```
#### Get info about a health check
```ts
const healthcheck: AWS.Route53.HealthCheck = await aws().route53()
  .healthCheck('healthCheckId').awsData();
```
#### Create a new health check
```ts
const createRequest: AWS.Route53.CreateHealthCheckRequest = { ... };
const healthCheck = await aws().route53().healthChecks().create(createRequest);
```
#### Delete a health check
```ts
await aws().route53().healthCheck('healthCheckId').delete();
```
## Hosted zones
#### Get all hosted zones in the account
```ts
const hostedZones: AWS.Route53.HostedZone[] = await aws().route53().hostedZones().awsData();
```
#### Get all record sets in a hosted zone
```ts
const recordSets: AWS.Route53.ResourceRecordSet[] = await this.aws.route53()
  .hostedZone('hostedZoneId').recordSets().awsData();
```
#### Create a record set in a hosted zone
```ts
await aws().route53()
  .hostedZone('hostedZoneId').recordSets()
  .create({
    SetIdentifier: '123ABC',
    Name: `api-dev.example.com`,
    Type: 'A',
    TTL: 10,
    Weight: 0,
    ResourceRecords: [
      { Value: '1.2.3.4' }
    ]
  });
```
#### Delete a record set in a hosted zone
```ts
const recordSet: AWS.Route53.ResourceRecordSet = ...
await aws().route53()
  .hostedZone('hostedZoneId').recordSets()
  .delete(recordSet);
```