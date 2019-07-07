Get info about all health checks in your AWS account
```ts
const healthchecks: AWS.Route53.HealthCheck[] = await aws().route53()
  .healthChecks().awsData();
```
Get info about a health check
```ts
const healthcheck: AWS.Route53.HealthCheck = await aws().route53()
  .healthCheck('healthCheckId').awsData();
```
Create a new health check
```ts
const createRequest: AWS.Route53.CreateHealthCheckRequest = { ... };
const healthCheck = await aws().route53().healthChecks().create(createRequest);
```
Delete a health check
```ts
await aws().route53().healthCheck('healthCheckId').delete();
```