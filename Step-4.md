### [[Previous Step|Step 3]]

# [cfg.ts](https://raw.githubusercontent.com/gunjandatta/sp-wp-editform/master/src/cfg.ts)

The [gd-sprest](https://gunjandatta.github.io/topics/automation) library has Helper components to make SharePoint development easier.

## Import the Components

```ts
import { Helper } from "gd-sprest";
```

## Create the Configuration

We will split the configuration into 2 separate install types: **Custom Actions** and **WebParts**.

_Note - The configurations can be combined to create a single install/uninstall script._

```js
/**
 * Configuration
 */
export const Configuration = {
    // Make the script globally available in the site collection
    CustomAction: Helper.SPConfig({
        CustomActionCfg: {
            Site: [
                {
                    Name: "bsDemo",
                    Title: "Bootstrap Demo",
                    Description: "Example webpart for a bootstrap webpart.",
                    Location: "ScriptLink",
                    ScriptBlock: "SP.SOD.registerSod('bsDemo', '/sites/demo/siteassets/bsDemo.min.js');"
                }
            ]
        }
    }),

    // Make the solution available through the webpart gallery
    WebPart: Helper.SPConfig({
        WebPartCfg: [
            {
                FileName: "demo-bootstrap-list.webpart",
                Group: "Demo",
                XML: `<?xml version="1.0" encoding="utf-8"?>
<webParts>
    <webPart xmlns="http://schemas.microsoft.com/WebPart/v3">
        <metaData>
            <type name="Microsoft.SharePoint.WebPartPages.ScriptEditorWebPart, Microsoft.SharePoint, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71e9bce111e9429c" />
            <importErrorMessage>$Resources:core,ImportantErrorMessage;</importErrorMessage>
        </metaData>
        <data>
            <properties>
                <property name="Title" type="string">Bootstrap List</property>
                <property name="Description" type="string">Displays a list in a bootstrap table.</property>
                <property name="ChromeType" type="chrometype">TitleOnly</property>
                <property name="Content" type="string">
                    &lt;div id="wp-bsDemo"&gt;&lt;/div&gt;
                    &lt;div id="wp-bsDemoCfg" style="display: none;"&gt;&lt;/div&gt;
                    &lt;script type="text/javascript"&gt;if(SP.SOD.executeOrDelayUntilScriptLoaded(function() { new BSDemo.WebPart(); }, 'bsDemo') == false) { LoadSodByKey("bsDemo"); }&lt;/script&gt;
                </property>
            </properties>
        </data>
    </webPart>
</webParts>`
            }
        ]
    })
};
```

#### Site Custom Action

The site custom action will execute the JavaScript on every page within the site collection. It will register the script to be located in the ```/sites/demo/siteassets/bsDemo.min.js``` file. This will not load the script on the page, but register it with the SharePoint Script-On-Demand (SOD) library.

#### WebPart

The webpart template will be copied to the webpart gallery. This short-cut will replicate creating a script editor webpart and setting the content to the following JavaScript.

```js
if(SP.SOD.executeOrDelayUntilScriptLoaded(function() { new BSDemo(); }, 'bsDemo') == false) { LoadSodByKey("bsDemo"); }
```

The above script can be translated to the JavaScript below.

```js
function main() {
  new BSDemo();
}

if(SP.SOD.executeOrDelayUntilScriptLoaded(main, "bsDemo") == false) {
  LoadSodByKey("bsDemo");
}
```

The above script will execute a request to the SharePoint Script-on-Demand (SOD) library to see if the **bsDemo** library has been loaded. If so, to execute the **main** method. The function will return **false** if the library isn't loaded. If the library hasn't been loaded, we will make a request the SharePoint SOD library to load the script. After the script is loaded, it will execute the **main** method.

### [[Next Step|Step 5]]