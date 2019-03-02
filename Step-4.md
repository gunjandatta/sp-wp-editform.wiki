### [[Previous Step|Step 3]]

# [cfg.ts](https://raw.githubusercontent.com/gunjandatta/sp-wp-editform/master/src/cfg.ts)

The [gd-sprest](https://gunjandatta.github.io/topics/automation) library has Helper components to make SharePoint development easier.

## Import the Components

```
import { Helper } from "gd-sprest";
```

## Create the Configuration

Utilize the intellisense to help build the configuration. The configuration has the ability to create custom actions against the site collection and/or web. We will create a custom action that will be deployed against the web for this demo.

```
/**
 * Configuration
 */
export const Configuration = Helper.SPConfig({
});
```

### [[Next Step|Step 5]]