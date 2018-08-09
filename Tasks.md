# Getting tasks list:

```bash
gulp --tasks
```

```bash
├── config
├── pull
├── push
├── live-reload
├── masterpage
├── custom-actions
├── build
├── watch
├── live
├── clean
├── analyze
└── features:disable-mds
```

## Config

```bash
gulp config
```

Inits SharePoint credentials prompt wizard.

Wizard is implemented using [node-sp-auth-config](https://github.com/koltyakov/node-sp-auth-config) library.

After config is done, auth settings are dumped to './config/private.json'.

The second run of the task checks './config/private.json' and do not prompt if it exists and all parameters for a specific are auth strategy are provided.

To force prompts dialog use:

```bash
gulp config --init
```

## Pull

```bash
gulp pull
```

Initiates download of all remote assets from `spFolder` to `./dist` folder.

This task can be useful if one is intended to check if the assets in SharePoint had been changed since last publish or in migration scenarios when some assets are already created in SharePoint (with SharePoint Designer, for instance).

## Build front-end

```bash
gulp build
```

Build task combines multiple build actions, such as:

### Production build

```bash
gulp build --prod
```

Used with Webpack build.

### Build subtasks

A specific subtasks can be provided as `gulp build` parameters:

Parameter | Description
----------|------------
--webpack | webpack'ing .ts to single app.js buldle
--css-custom | bundling custom css (from .scss)
--copy-assets | copying static content
--js-libs | bundling JavaScript libraries
--css-libs | bundling CSS libraries or custom .css
--masterpage | .hbs to .masterpage
--layouts | .hbs to .aspx layouts
--webparts | compiles .hbs CEWPs

```bash
gulp build --prod --webpack --webparts
```

Starts webparts and webpack tasks, also uses production build configs.

## Publish (push)

```bash
gulp push
```

Uploads and publishes `./dist` folder's content to remote `spFolder` in SharePoint.
The task uses [gulp-spsave](https://github.com/s-KaiNet/gulp-spsave) for delivering assets to SharePoint.

## Watching assets

### Standard watch

```bash
gulp watch
```

Watches local files for changes and initiates build and publishing of changed sources.

The task watches for the following sources:

- src
  - masterpage
    - [watches masterpage .hbs]
    - layouts
      - [watches layouts.hbs files]
  - scripts
    - [watches for .ts files changes]
  - styles
    - [watches for .scss files changes]
  - webpartc
    - [watches for .hbs files changes]

### Watch in productions mode

```bash
gulp watch --prod
```

### Watch with page live-reload

```bash
gulp live
```

Does the same as `gulp watch`, but also emits changed files paths within the live-reload local server.

Implements socket proactive reload using [sp-live-reload](https://github.com/koltyakov/sp-live-reload) library.

## Deployment helpers

### Apply custom masterpage

```bash
gulp masterpage
```

Applies custom masterpage to the SPWeb. 

### Restore Seattle masterpage

```bash
gulp masterpage --uninstall
```

### Live-reload install

```bash
gulp reload
```

Installs live-reload client script globally on SPWeb as a User ScriptLink custom action.

### Live-reload uninstall

```bash
gulp reload --uninstall
```

Remove live-reload client script custom action from SPWeb.

### Custom actions

```bash
gulp custom-actions
```

Provisions custom actions from `app.json` settings.

```bash
gulp custom-actions --uninstall
```

Removes custom actions based on project namespace prefix.

## Clean

```bash
gulp clean
```

Deletes `./dist` and temporary fonders. 

## Analyze

```bash
gulp analyze
```

Initiates bundles analyzer.