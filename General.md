> [!IMPORTANT]
> Before making API calls, client must be [initialized](https://github.com/Lazco-Studio/VirtFusion/wiki/Initialization).

## Test Connection
[Official documentation](https://docs.virtfusion.com/api/#api-General-Test_Connection)
```ts
const requestTimeout = 1 * 1000; // default is 3 seconds
const testConnection = await virtfusion.general.testConnection({
  timeout: requestTimeout,
});
```