**TODO: change subgenerators for feature based**

#### yo iac:...
A handy and fast way to create different angular components, handling all the boilerplate for you.
The `<moduleName>` is optional and defaults to the main module when left blank
```sh
yo iac:constant <constantName> <moduleName>
yo iac:controller <controllerName> <moduleName>
yo iac:directive <directiveName> <moduleName>
yo iac:filter <filterName> <moduleName>
yo iac:pair <pairName> <moduleName> # creates controller & template
yo iac:template <templateName> <moduleName>
yo iac:service <serviceName> <moduleName>
```
If you have `gulp watch` running, gulp will automatically inject your new files into your application and they will be available right away.

#### yo iac:module - creates a new module
**Important**: While we are particularly proud of this feature, please note that using modules is only useful in large projects. We recommend that you only use them, if you know why you want to use them in your project. In our experience for most projects using one module is just fine.

1. `yo iac:module <moduleName>` - create a new module
2. choose your template: `sidemenu`, `tabs` or `blank`
2. add your module to the `app/app.js`:

  ```js
  'use strict';
  angular.module('myProject', [
    // your modules
    'main',
    '<newModuleName>'
  ]);
  ```
3. restart your `gulp watch` task
3. in your browser, depending on the template you chose, navigate to `http://localhost:9000/#`
  - `/<module-name-in-kebap-case>` for `blank` templates
  - `/<module-name-in-kebap-case>/list` for `sidemenu` and `tabs` templates
4. **Done!** - see your new module in action!
