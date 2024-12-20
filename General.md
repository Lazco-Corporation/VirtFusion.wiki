> [!IMPORTANT]
> Before making API calls, client must be [initialized](https://github.com/Lazco-Studio/VirtFusion/wiki/Initialization).

## Test Connection
```ts
const requestTimeout = 1 * 1000; // default is 3 seconds
const testConnection = await virtfusion.general.testConnection({
  timeout: requestTimeout,
});
```