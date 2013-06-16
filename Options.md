## Assemble Options

### [[options.data|Options Data]]
Type: `Object|Array` (optional)
Default: `src/data`

Retrieves data from any specified `JSON` and/or `YAML` files to populate the templates when rendered. Data gets passed through the `data` object to the options on the assemble task, and then to the context in your templates. Also useful for specifying [[configuration]] data.

``` js
options: { data: 'src/data/**/*.{json,yml}' }
```

Note that `assemble` merges the task and target-level data for `options.data`.

### [[options.layout|Options Layout]]
Type: `String` (optional)
Default: `undefined`

Layouts are optional and may be defined at the task and/or [target][tasks-and-targets] level. _Unlike Jekyll_, Assemble requires a file extension since you are not limited to using a single file type.

[tasks-and-targets]: http://gruntjs.com/configuring-tasks#task-configuration-and-targets

``` js
options: { layout: 'src/layouts/default.hbs' }
```

### [[options.assets|Options Assets]]
Type: `String` (optional)
Default: `undefined`

Path to the "assets" or "public" directory that will be used by dest files. Assemble uses path in the `assets` option to generate a relative path from dest files to the given "assets" directory. The "assets" folder commonly contains the CSS, JavaScripts, images and other similar files for a project. The `assets` option may be defined at the task or target-level.

``` js
options: { assets: 'docs/assets' }
```

### [[options.partials|Options Partials]]
Type:  `Object|Array` (optional)
Default: `undefined`

Specifies the Handlebars partials files, or paths to the directories of files to be used. 

``` js
options: { partials: 'src/partials/**/*.hbs' }
```
Note that `assemble` merges the task and target-level data for `options.partials`.


### options.flatten
Type: `Boolean`
Default: `false`

Remove anything after (and including) the first "." in the destination path, then append this value. In other words, when they are are generated from different source folders this "flattens" them into the same destination directory. See [building the files object dynamically][files-object] for more information on files formats.


### [[options.ext|Options Ext]]
Type: `String` (optional)
Default: `.html`

Specify the file extension to be used for destination files. For example:

``` js
assemble: {
  // Build sitemap from JSON and templates
  sitemap: {
    options: { ext: '.xml'},
    files: {
      '.': ['path/to/sitemap.tmpl']
    }
  },
  // Build README from YAML and templates
  readme: {
    options: { ext: '.md' },
    files: {
      '.': ['path/to/readme.tmpl']
    }
  }
}
```

Learn more about the [[ext option|ext]].


### [[options.engine|Options Engine]]
Type: `String` (optional)
Default: `handlebars`

The engine to use for processing client-side templates. Assemble ships Handlebars as the default template engine, to learn more about adding other template engines please read the documentation on [[assemble methods|methods]].

Also, we welcome pull requests for additional template engines. If you have questions please create an [Issue][assemble-issues].


### [[options.helpers|Options Helpers]]
Type: `Object|Array` (optional)
Default: 100+ helpers from [helper-lib][] 

Assemble depends on [helper-lib][], an external library which includes more than **100 Handlebars helpers**. So any helpers from that project may be used in your templates. 

If you wish for Assemble to use custom helpers with Handlebars or any specified template engine, just provide the path to the helper or helpers in `options.helpers`:  

``` js
options: { helpers: 'your/custom/helpers' }
```

[helper-lib]: http://github.com/assemble/helper-lib


## [[YAML Front-Matter]] Options

### [[options.layout|Options Layout]]
type: `string`
default: `undefined`

Specifies the [[layout|Layouts]] file to be used. Layouts defined in [[YFM|YAML front matter]] will override layouts defined in the Gruntfile.


### options.published
type: `boolean`
default: true



## Custom Options

Custom, user-defined variables may be specified in the [[options]] of the assemble task or target. Any variables defined in the options will be added to the _root of the data context_ and thus they will also be available in any templates. 

For example, given we have specified the custom option `production`:

``` js
assemble: {
  options: {
    production: false
  },
  ...
}
```
And given the following templates:

``` html
{{#if production}}
<script src="dist/assets/script.min.js"></script>
{{else}}
<script src="dist/assets/script.js"></script>
{{/if}}
```
Since `production: false` is defined in the Assemble [[task options|Options]], the following HTML with the _non-minified_ script tag will be rendered:

``` html
<script src="dist/assets/script.js"></script>
```

### Example: Including/Excluding Content

A common use case for specifying custom options is for easily "including" or "excluding" content based on current "development status", such as `dev` or `prod`. 

``` javascript
assemble {
  site: {
    options: { prod: false },
    files: {
      'site/': ['src/pages/*.hbs']
    }
  }
}
```

In your templates, to include or exclude content based on current development status, just add the `prod` variable to an `{{#if}}` statement:

``` handlebars
{{#if prod}}
<link href="assets/bootstrap.min.css" rel="stylesheet">
{{else}}
<link href="assets/bootstrap.css" rel="stylesheet">
{{/if}}
```


## Related info: 
* [[Gruntfile]]
* [[Variables]]
* [[Markdown Options|Markdown]]
* [[YAML Options]]* 


---
_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
