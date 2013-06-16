## Built-in Variables

### `assemble.options`
Assemble includes a number of built-in variables with pre-defined behavior, the values of these variables can be defined in the `assemble.options` at the task or target level. 

* [[`assets`|Options Assets]]: directory that contains commonly used "assets" for a project, such as images, fonts, javascripts and stylesheets. Assemble will generate a relative path from dest files to the given `assets` directory.
* [[`data`|Options Data]]: path to data files to supply the data that will be passed into templates.
* [[`engine`|Options Engine]]: engine to be used for processing templates. Handlebars is the default.
* [[`helpers`|Options Helpers]]: path to custom helper(s) to be registered and used by the current template engine. Handlebars is the default.
* [[`ext`|Options Ext]]: extension to be used for `dest` files.
* [[`layout`|Options Layout]]: [[Layouts]] are optional and assemble will build [[pages]] without one. However, when a layout is specified the file _must contain a `{{> body }}`_ tag, since this tag indicates where the content from each file in a target should be inserted. Also see 
* [[`partials`|Options Partials]]: the partials or "includes" to be used with [[pages]].
* [[`collections`|Options Collections]]:
* `removeHbsWhitespace`: remove extraneous whitespace added by Handlebars in rendered files.
* [[`{{> body }}`|Layouts]]: Whenever a layout is used, the `{{> body }}` tag must be included in order for content from pages to be "pulled in".

Also see the [[Options wiki page]]


### Page variables
The following variables are defined on the `page` object, which exposes data for the "current page" at build time:

* `{{basename}}`: Equivalent to node [path.basename][path-basename], returns the basename for the current page from the root of the context. Example: `{{basename 'index.html'}}`, returns "index", can also be used with the [[`page`|Pages]] variable: `{{basename page}}`.
* `{{dirname}}`: equivalent to node [path.dirname][path-dirname].
* `{{ext}}`: equivalent to node [path.extname][path-extname].
* `{{extname}}`: alias for `ext`
* `{{filename}}`: equivalent to ([path.basename][path-basename] + [path.extname][path-extname]), `{{filename 'index.html'}}`, returns `index.html`. Can also be used with `page` variable: `{{filename page}}`.
* `{{pagename}}`: alias for `basename`.
* `{{pageName}}`: deprecated, use `pagename` or `filename`

[path-basename]: http://nodejs.org/api/path.html#path_path_basename_p_ext
[path-extname]: http://nodejs.org/api/path.html#path_path_extname_p
[path-dirname]: http://nodejs.org/api/path.html#path_path_dirname_p



### Example usage

``` js
assemble: {
  // Task options
  options: {
    data: ['src/one/*.json']
  },
  ghpages: {
    // Target options
    options: {
      data: ['src/two/*.{yml,json}']
    }
    files: { 'docs/': ['src/templates/*.hbs'] }
  }
}
```

## YAML Front-Matter Variables

* `categories`: a catetory, or an array of categories that are associated with this page. These should be provided in the yaml header.
* `tags`: List of tag objects that are associated with this page. These should be provided in the yaml header.
* `next`: The full/relative? URL to the "next" page. The next page will be the next page from the pages list. Can be overridden in the yaml header.
* `previous`: The full/relative? URL to the "previous" page. The previous page will the previous page from the pages list. Can be overridden in the yaml header.
* `custom`: Any custom front matter that you specify will be available under `page`. For example, if you specify `something: true` in a page's front matter, that value will be available in templates as `page.something`"
* `layout`: the layout to be used for the current page. Overrides any layouts defined in the `assemble.options`, at the task and target level, 
* `published`: Use `published: false` in the [[YFM|YAML Front Matter]] of a page to exclude the page from being rendered. 

``` yaml
---
title: Just testing some stuff on this page, it should not be published
published: false
---
```

## Collections

### Built-in Collections
Assemble currently includes the following built-in collections:

* `pages`: list of pages in a target. Pages can be excluded from a "collection" with `published: false`
* `categories`: lists of all the category objects
* `tags`: lists of all tag objects
* `paginate` (planned)


### Collection items
You may then add items to collections in the YAML front matter of any files that should include those collections:

* `categories.category`: 
* `tags.tag`:

```yaml
---
title: My Blog
archives:
  - 2013
  - May
  - 12
---
```

### Custom collections
Built-in collections can be used in conjunction with custom `collections`, defined in the `options` block of the `assemble` task or target:

Using the `collections` array in the options of the `assemble` task or target, you may specify as many custom collections as you require. For example:

```js
assemble: {
  options: {
    collections: ['archives', 'posts']
  },
  main: {
    options: {
      collections: ['items', 'products']
    },
    files: {}
  }
}
```

### Collection inflection
Collection methods currently use the [inflection](https://github.com/dreamerslab/node.inflection) library to convert a collection's item key into the correct syntax:

* `tags` converts to: `{ tag: 'ficus', pages: [] }`
* `categories` converts to: `{ category: 'trees', pages: [] }`

If words you wish to use are either missing or don't work properly, please let us know by [creating an Issue](https://github.com/assemble/assemble/issues/) on Assemble's GitHub repository.


## User-defined variables / custom options 
You may add any custom variable you require to the `assemble` task or target options. Custom variables are added to the _root of the data context_ and be available in any templates. 

For example, given that the custom variable `production` is set to `false`:

``` js
assemble: {
  options: {
    production: false
  },
  ...
}
```
This template:

``` html
{{#if production}}
<script src="dist/assets/script.min.js"></script>
{{else}}
<script src="dist/assets/script.js"></script>
{{/if}}
```
Will render the HTML for the _non-minified_ script tag:

``` html
<script src="dist/assets/script.js"></script>
```

### Example User-defined Variables

* `title`: page title provided by the page yaml header
* `url`: full URL of the page from the page root
* `date`: date the page was generated


## Grunt.js Options:
* `expand` Set to `true` to enable the following options:
* `cwd` All `src` matches are relative to (but don't include) this path.
* `src` Pattern(s) to match, relative to the `cwd`.
* `dest` Destination path prefix.
* `ext` Replace any existing extension with this value in generated `dest` paths.
* `flatten` Remove all path parts from generated `dest` paths.
* `rename` This function is called for each matched `src` file, (after extension renaming and flattening). The `dest` and matched `src` path are passed in, and this function must return a new `dest` value.  If the same `dest` is returned more than once, each `src` which used it will be added to an array of sources for it.


## Related info

* [[options]]



---
_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
