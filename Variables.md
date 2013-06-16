# Built-in Variables

You won't see the following in Assemble: 

* A requirement to use `_config.yml`, or `config.json`, or `config` anything. Instead, Assemble provides [`options.data`](#options-data), which enables you to use your own conventions for configuration. You can name your files however you want, or put them in whatever directory you want. It's up to you.
* Required directories for `_layouts`, `_posts` or `_anything-else`. Assemble is Grunt.js plugin, so you have as much flexibility as you would with any other Grunt.js plugin. Your project structure is whatever you want it to be. You can put your layouts, pages, posts, partials or any other files wherever you want them to be. You can use an `includes` directory instead of `partials`. In fact, you could add a hundred [targets]() in the assemble task in your Gruntfile, and use a different convention for each one if you had a reason. 
* "blog awareness". Which really means "if you put your stuff in a specific folder, and you name it exactly as required, then the parser will find your pages and render them into a blog". But Assemble isn't worried about where you go, and how long you'll be out. You're a semi-responsible very bearded adult, you should be able to make your own choices. Bottom line: Assemble is "beard aware". Wait... Assemble helps you make choices about your beard. Nevermind let's just move on.

## `assemble.options` variables
Assemble includes a number of built-in variables with pre-defined behavior, the values of these variables can be defined in the `assemble.options` at the task or target level. 

* `assets`
* `data`
* `engine`
* `helpers`
* `ext`
* `layout`: Layouts are optional and assemble will build pages without one. However, when a layout is specified the file _must contain a `{{> body }}`_ tag, since this tag indicates where the content from each file in a target should be inserted.
* `partials`
* `collections`
* `removeHbsWhitespace`: 
* `{{> body }}`: Although layouts are optional, this tag is required for content to be pulled into a layout.


## Page variables
The following variables are defined on the `page` object, which exposes data for the "current page" at build time:

* `absolute`: 
* `basename`: equivalent to node [path.basename][path-basename]. `{{basename 'index.html'}}`, returns `index`, can also be used with `page` variable: `{{basename page}}`.
* `dirname`:
* `ext`:
* `extname`:
* `filename`: equivalent to ([path.basename][path-basename] + [path.extname][path-extname]), `{{filename 'index.html'}}`, returns `index.html`. Can also be used with `page` variable: `{{filename page}}`.
* `pageName`: deprecated, use `pagename` or `filename`
* `pagename`: returns basename for current page from the root of the context

[path-basename]: http://nodejs.org/api/path.html#path_path_basename_p_ext
[path-extname]: http://nodejs.org/api/path.html#path_path_extname_p


### Contexts (? @doowb, how should this be described?)

* `this`: example: `this.title`
* `page`: example: `page.title`
* `root`: example: `title`

* `options.page`: exposes data for the "current" page at build time
* `options.pages`: 
* `options.dest`:
* `options.src`:


## Grunt.js Options:
* `expand` Set to `true` to enable the following options:
* `cwd` All `src` matches are relative to (but don't include) this path.
* `src` Pattern(s) to match, relative to the `cwd`.
* `dest` Destination path prefix.
* `ext` Replace any existing extension with this value in generated `dest` paths.
* `flatten` Remove all path parts from generated `dest` paths.
* `rename` This function is called for each matched `src` file, (after extension renaming and flattening). The `dest` and matched `src` path are passed in, and this function must return a new `dest` value.  If the same `dest` is returned more than once, each `src` which used it will be added to an array of sources for it.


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

### YAML Front-Matter Variables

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


## Custom options / user-defined variables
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


---

_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
