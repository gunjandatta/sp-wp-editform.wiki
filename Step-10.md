### [[Previous Step|Step 9]]

# Demo

Now that we have built the solution, we'll demo it in SharePoint Online. These solutions are designed to work in SP 2013 and SharePoint Online Classic Pages only. For modern pages, you will need to use a SPFx project. Make sure you view the site in "Classic Mode".

## Copy Assets

The custom action's configuration has the ```bsDemo.js``` file in the ```/sites/demo/siteassets``` folder. Copy the file to the site assets folder.

## Install the Solution

### Load the Library

Press F-12 to access the browser's console. Type the following into the console:

```
var s = document.createElement("script"); s.src = "/sites/demo/siteassets/bsDemo.js"; document.head.appendChild(s);
```

This will load our library and make the ```BSDemo``` global variable available.

_Note - You may need to turn off the Minimal Download Strategy (MDS) web feature._

### Register the Script with SP SOD

Register the script with the site collection, by installing the custom action configuration.

```
BSDemo.Configuration.CustomAction.install();
```

_Note - If you are using IE, the 'Promise' library will need to be included. Reference the [webpack configuration](https://gunjandatta.github.io/dev/webpack) documentation for additional details._

### Add the WebPart

Make the webpart available to the site collection, by installing the webpart configuration.

```
BSDemo.Configuration.WebPart.install();
```

[[https://github.com/gunjandatta/sp-wp-editform/blob/master/images/install-solution.png|alt=install solution]]

## Add WebPart to Page

Create a blank webpart page, edit it and add this webpart to it.

[[https://github.com/gunjandatta/sp-wp-editform/blob/master/images/add-wp.png|alt=add webpart]]

After the page refreshes, edit the configuration and select the test list we created.

[[https://github.com/gunjandatta/sp-wp-editform/blob/master/images/wp-cfg.png|alt=webpart configuration]]

Save the webpart, wait for the page to refresh and close the page to view the list data.

[[https://github.com/gunjandatta/sp-wp-editform/blob/master/images/view-wp.png|alt=view list table]]

[[https://github.com/gunjandatta/sp-wp-editform/blob/master/images/view-wp-edit-form.png|alt=view list item edit form]]

## Uninstall the solution

To uninstall the solution, simply run the following:

```
BSDemo.Configuration.CustomAction.uninstall();
BSDemo.Configuration.WebPart.uninstall();
```

[[https://github.com/gunjandatta/sp-wp-editform/blob/master/images/uninstall-solution.png|alt=uninstall solution]]

### [[Next Step|Step 11]]