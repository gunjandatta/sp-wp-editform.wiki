### [[Previous Step|Step 7]]

# [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonbtn/master/src/index.ts)

The main source file will create the global variable for this project.

## Import the Project Components

```ts
import { Configuration } from "./cfg";
import { WebPart } from "./wp";
```

## Import the Styling

If you are using custom styles, you will need to import the styles.

```ts
import "./styles.scss";
```

## Global Variable

We will create a global variable for the configuration.

```
// Create a global variable for the configuration
window["DemoRibbonMenu"] = { Configuration };
```

## Create Ribbon Button

Since the custom action loads this library, we'll want to create an instance of the ribbon link when it's loaded. We'll want to wait for the page to be loaded, to ensure the top ribbon element is available.

```
// Wait for the page to be loaded
window.addEventListener("load", () => {
    // Create an instance of the ribbon menu
    Menu();
});
```

### [[Next Step|Step 9]]