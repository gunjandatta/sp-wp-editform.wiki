### [[Previous Step|Step 7]]

# [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonbtn/master/src/index.ts)

The main source file will create the global variable for this project.

## Import the Project Components

```ts
import { Helper } from "gd-sprest";
import { Configuration } from "./cfg";
import { WebPart } from "./wp";
```

### Import the Styling (Optional)

If you are using custom styles, you will need to import the styles.

```ts
import "./styles.scss";
```

## Global Variable

We will create a global variable for the configuration.

```ts
// Create the global variable
window["BSDemo"] = {
    Configuration,
    WebPart
};
```

## Notify the SharePoint Script-on-Demand (SOD) Library

Any script waiting for this library to be loaded will need to be notified that it can be executed. For this demo, the webpart contains the script to load the ```bsDemo.min.js``` script from the SP SOD library. When this script is loaded, the JavaScript line below will notify the SP SOD library to notify the webpart to run the waiting load function.

```ts
// Notify the SharePoint Script-on-Demand (SOD) Library
Helper.SP.SOD.notifyScriptLoadedAndExecuteWaitingJobs("bsDemo");
```

### [[Next Step|Step 9]]