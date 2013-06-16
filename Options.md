## Assemble Options

### data
Type: `Object|Array` (optional)
Default: `src/data`

Retrieves data from any specified `JSON` and/or `YAML` files to populate the templates when rendered. Data gets passed through the `data` object to the options on the assemble task, and then to the context in your templates. Also useful for specifying [[configuration]] data.

``` js
options: { data: 'src/data/**/*.{json,yml}' }
```

Note that `assemble` merges the task and target-level data for `options.data`.

### layout
Type: `String` (optional)
Default: `undefined`

Layouts are optional and may be defined at the task and/or [target][tasks-and-targets] level. _Unlike Jekyll_, Assemble requires a file extension since you are not limited to using a single file type.

[tasks-and-targets]: http://gruntjs.com/configuring-tasks#task-configuration-and-targets

``` js
options: { layout: 'src/layouts/default.hbs' }
```

### assets
Type: `String` (optional)
Default: `undefined`

Path to the "assets" or "public" directory that will be used by dest files. Assemble uses path in the `assets` option to generate a relative path from dest files to the given "assets" directory. The "assets" folder commonly contains the CSS, JavaScripts, images and other similar files for a project. The `assets` option may be defined at the task or target-level.

``` js
options: { assets: 'docs/assets' }
```

### partials
Type:  `Object|Array` (optional)
Default: `undefined`

Specifies the Handlebars partials files, or paths to the directories of files to be used. 

``` js
options: { partials: 'src/partials/**/*.hbs' }
```
Note that `assemble` merges the task and target-level data for `options.partials`.


## flatten
Type: `Boolean`
Default: `false`

Remove anything after (and including) the first "." in the destination path, then append this value. In other words, when they are are generated from different source folders this "flattens" them into the same destination directory. See [building the files object dynamically][files-object] for more information on files formats.

### ext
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


### engine
Type: `String` (optional)
Default: `handlebars`

The engine to use for processing client-side templates. Assemble ships Handlebars as the default template engine, to learn more about adding other template engines please read the documentation on [[assemble methods|methods]].

Also, we welcome pull requests for additional template engines. If you have questions please create an [Issue][assemble-issues].


### helpers
Type: `Object|Array` (optional)
Default: 100+ helpers from [helper-lib][] 

Assemble depends on [helper-lib][], an external library which includes more than **100 Handlebars helpers**. So any helpers from that project may be used in your templates. 

If you wish for Assemble to use custom helpers with Handlebars or any specified template engine, just provide the path to the helper or helpers in `options.helpers`:  

``` js
options: { helpers: 'your/custom/helpers' }
```

[helper-lib]: http://github.com/assemble/helper-lib


### YAML Front Matter Options

#### layout
type: `string`
default: `undefined`

Specifies the `layout` file to be used. Layouts defined in YFM will override layouts defined in the Gruntfile.


#### published
type: `boolean`
default: false



### Custom Options

Custom, user-defined variables may be specified in the `options` of the assemble task or target. Any variables defined in the options will be added to the _root of the data context_ and thus they will also be available in any templates. 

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
Since `production: false` is defined in the Assemble task options, the following HTML with the _non-minified_ script tag will be rendered:

``` html
<script src="dist/assets/script.js"></script>
```

#### Example: Include/Exclude Content

A common use case for specifying custom options is for easily "including" or "excluding" content based on current "development status", such as `dev` and `prod`. 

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


Following is a brief exerpt from the Grunt.js wiki, please see [Grunt.js Wiki: Configuring Tasks](https://github.com/gruntjs/grunt/wiki/Configuring-tasks) for more information. Grunt.js offers far more functionality than what we reference here.

### Grunt.js Options

Inside a task configuration, an `options` property may be specified to override built-in defaults.  In addition, each target may have an `options` property which is specific to that target.  Target-level options will override task-level options.

The `options` object is optional and may be omitted if not needed.

```js
grunt.initConfig({
  concat: {
    options: {
      // Task-level options may go here, overriding task defaults.
    },
    foo: {
      options: {
        // "foo" target options may go here, overriding task-level options.
      },
    },
    bar: {
      // No options specified; this target will use task-level options.
    },
  },
});
```

#### Building the Files Object Dynamically

When you want to process many individual files, a few additional properties may be used to build a files list dynamically. These properties may be specified in both "Compact" and "Files Array" mapping formats. (from [Grunt.js Wiki: Configuring Tasks](https://github.com/gruntjs/grunt/wiki/Configuring-tasks))

* `expand` Set to `true` to enable the following options:
* `cwd` All `src` matches are relative to (but don't include) this path.
* `src` Pattern(s) to match, relative to the `cwd`.
* `dest` Destination path prefix.
* `ext` Replace any existing extension with this value in generated `dest` paths.
* `flatten` Remove all path parts from generated `dest` paths.
* `rename` This function is called for each matched `src` file, (after extension renaming and flattening). The `dest` and matched `src` path are passed in, and this function must return a new `dest` value.  If the same `dest` is returned more than once, each `src` which used it will be added to an array of sources for it.

[grunt-target]: (http://github.com/gruntjs/grunt/)


## Related info: 
* [[Variables]]
* [[Markdown Options|Markdown]]
* [[YAML Options]]* 


---
_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
