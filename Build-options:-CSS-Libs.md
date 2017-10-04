Build tools can bundle 3rd party CSS libraries.

Libraries' CSS paths are configured in `./config/app.json` within the following parameters:

```javascript
{
  ...
  "bundleCSSLibsFiles": [
    "./node_modules/datatables/media/css/jquery.dataTables.min.css"
  ],
  ...
}
```

It's recommended installing 3rd parties using `npm` or `bower` then configuring bundling within the build tools.