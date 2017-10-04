# Getting tasks list:

```bash
gulp --tasks
```

```bash
├── config
├─┬ pull
│ └── config
├─┬ push
│ └── config
├─┬ reload:install
│ └── config
├─┬ reload:retract
│ └── config
├─┬ masterpage:restore
│ └── config
├─┬ masterpage:apply
│ ├── logo:apply
│ └── config
├─┬ logo:apply
│ └── config
├─┬ build
│ ├── build:webpack
│ ├── build:css-custom
│ ├── build:copy-assets
│ ├── build:js-libs
│ ├── build:css-libs
│ ├── build:masterpage
│ ├── build:layouts
│ └── build:webparts
├─┬ build:js-libs
│ └── config
├─┬ build:webpack
│ └── config
├─┬ build:css-libs
│ └── config
├─┬ build:css-custom
│ └── config
├─┬ build:copy-assets
│ └── config
├─┬ build:masterpage
│ └── config
├─┬ build:layouts
│ └── config
├─┬ build:webparts
│ └── config
├─┬ watch
│ └── config
├─┬ live
│ └── config
├─┬ tsc
│ └── config
├── tslint
└── clean
```

## Config

```bash
gulp config
```

Inits SharePoint credentials prompt wizard.
Wizard is implemented гыштп [node-sp-auth-config](https://github.com/koltyakov/node-sp-auth-config) library.

After config is done, auth settings are dumped to './config/private.json'.

Second run of the task checks './config/private.json' and do not prompt if it exists and all parameters for a specific are auth strategy are provided.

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

### Bundling scripts (typescript, javascript)

```bash
gulp build:webpack
```

### Bundling custom styles from SCSS

```bash
gulp build:css-custom
```

### Copying static resources

```bash
gulp build:copy-assets
```

### Bundling 3-rd party script libraries

```bash
gulp build:js-libs
```

### Bundling 3-rd party styles (CSS) libraries

```bash
gulp build:css-libs
```

### Compiling masterpage template

```bash
gulp build:masterpage
```

### Compiling layouts templates

```bash
gulp build:layouts
```

### Compiling content editor sources webparts

```bash
gulp build:webparts
```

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
The task watches for following sources:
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

### Watch with page live-reload

```bash
gulp live
```

Does the same as `gulp watch`, but also emits changed files paths within the live-reload local server.
Implements socket proactive reload using [sp-live-reload](https://github.com/koltyakov/sp-live-reload) library.

## Deployment helpers

### Apply custom masterpage

```bash
gulp masterpage:apply
```

Applyis custom masterpage to the SPWeb. 

### Restore Seattle masterpage

```bash
gulp masterpage:restore
```

### Apply custom logo

```bash
gulp logo:apply
```

### Live-reload install

```bash
gulp reload:install
```

Installs live-reload client script globally on SPWeb as a User ScriptLink custom action.

### Live-reload uninstall

```bash
gulp reload:retract
```

Remove live-reload client script custom action from SPWeb.

## Other

### TypeScript

#### Compile

```bash
gulp tsc
```

Compiles .ts files.

#### Linting

```bash
gulp tslint
```

Checks .ts files with TSLint.

## Clean

```bash
gulp clean
```

Deletes `./dist` folder. 
The task is used as a child in a build process to clean up `./dist` before building from sources.
