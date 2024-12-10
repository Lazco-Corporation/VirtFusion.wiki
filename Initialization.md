Before making API calls, initialize the client with the required configuration:
```ts
import { VirtFusionV1 } from "virtfusion";

const virtfusion = new VirtFusionV1();

virtfusion.init({
  host: process.env.VIRTFUSION_API_HOST, // API base URL
  token: process.env.VIRTFUSION_API_KEY, // API token
  useHttps: true, // Set to false for HTTP
});
```