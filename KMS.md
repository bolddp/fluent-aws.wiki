#### Get metadata for all keys
```ts
const keys: AWS.KMS.KeyMetadata[] = await aws().kms().keys().awsData();
```

#### Get metadata for a key
```ts
const keys: AWS.KMS.KeyMetadata = await aws().kms().key('keyId').awsData();
```

#### Get all key aliases
```ts
const aliases: AWS.KMS.AliasListEntry[] = await aws().kms().aliases().awsData();
```

#### Get a key by its alias
```ts
const key: AWS.KMS.KeyMetadata = await aws().kms().alias('keyAlias').key().awsData();
```
