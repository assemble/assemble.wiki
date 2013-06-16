# Helpers

Helpers manipulate the output of variables, and for the most part helper expressions follow this pattern: `{{ helper_name variable_name }}`. For example:

```
<title>{{ uppercase title }}</title>
```
Renders to:

```
<title>PAGE TITLE</title>
```

## [helper-lib][]
[helper-lib][] is built into Assemble by default, enabling you to use more than **100 Handlebars helpers** from that library in your templates. Although most helpers from [helper-lib][] can be used with any Handlebars project, however a handful of helpers were created specifically for Assemble, including:

* **dirname**: Returns the absolute path to the given file/directory. Would return: `path/to/variables.md`. Usage: `{{dirname [path]}}`
* **pagename**: Returns the full-name of a given file. Would return: `variables.md`. Usage: `{{filename "docs/toc.md"}}`
* **filename**: Can be used as an alternate for `pagename`. 
* **basename**: Returns the basename of a given file. Would return: `variables` Usage: `{{base "docs/toc.md"}}`
* **extension**: Returns the extension of a given file. Would return: `.md` Usage: `{{extension "docs/toc.md"}}`
* **ext**: Can be used as an alternate for`extension`. 
* **relative**: Returns the derived relative path from file A to file B. Usage: `{{relative [from] [to]}}`. This can also be used with `page` and `pages`.
* **markdown**: Markdown block helper enables writing markdown inside HTML and then renders the markdown as HTML inline with the rest of the page. Usage: `{{#markdown}}{{/markdown}}`
* **md**: Markdown helper used to read in a file and inject the rendered markdown into the HTML. Usage: `{{md [path]}}`
* **embed**: Embeds code from an external file as preformatted text. The first parameter requires a path to the file you want to embed. The second optional parameter allows forcing syntax highlighting for a specific language. Usage: `{{embed 'path/to/file.js'}}` or `{{embed 'path/to/file.hbs' 'html'}}`
* **jsFiddle**: Embed a jsFiddle, second parameter sets the desired tabs. Usage: `{{jsfiddle [id] [tabs]}}`
* **gist**: Downloads and embeds public GitHub Gists by adding only the Id of the Gist. Usage: `{{gist [id] [file]}}`
* **authors**: Reads in data from an "AUTHORS" file to generate markdown formatted author or list of authors for a README.md. Accepts a second optional parameter to a different file than the default. Usage: `{{authors}}` or `{{ authors [file] }}`
* **changelog**: Reads in data from an "CHANGELOG" file to generate markdown formatted changelog or list of changelog entries for a README.md. Accepts a second optional parameter to change to a different file than the default. Usage: `{{changelog [src]}}`
* **roadmap**: Reads in data from an "ROADMAP" file to generate markdown formatted roadmap or list of roadmap entries for a README.md. Accepts a second optional parameter to change to a different file than the default. Usage: `{{roadmap [src]}}`

Many additional helpers are available in the following categories:
* `assemble`
* `collections`
* `comparisons`
* `dates`
* `file`
* `html`
* `inflections`
* `logging`
* `markdown`
* `math`
* `miscellaneous`
* `numbers`
* `objects`
* `path`
* `special`
* `strings`
* `url`

Visit [helper-lib][] to learn more.

[helper-lib]: http://github.com/assemble/helper-lib "Extensive collection of Handlebars helpers"


## Registering custom helpers
Custom helpers may be loaded with the current engine via `options: { helpers: []}` in the assemble task or target. But _any helpers registered at the target level will override task-level helpers_.

Globbing patterns may be used to specify the path to the helpers to be loaded:

```js
assemble: {
  options: {
    helpers: ['./lib/helpers/**/*.js']
  }
}
```

Helpers can either be an object or a single `register` function. If `register` is on the object, then it calls the `register` function passing in the engine, otherwise each method is registered as a helper. For example, the following will result in 2 helpers being registered:

```js
module.exports.foo = function(msg) { return msg; };
module.exports.bar = function(msg) { return msg; };
```

And this will result in the `foo` helper getting register directly through Handlebars:

```js
module.exports.register = function(Handlebars, options) {
  Handlebars.registerHelper('foo', function(msg) {
    return msg;
  });
};
```

## Passing `assemble.options` into helpers
Any `assemble.options` may be passed to custom helpers when the helper defines the `register` method. For example:

Given our `Gruntfile.js` has the following `assemble` task configuration:

```js
assemble: {
  options: {
    version: '0.1.0', // or we could use '<%= pkg.version %>'
    helpers: ['lib/helpers/**/*.js']
  },
  blog: {
    files: {
      'articles/': ['src/posts/*.md']
    }
  }
}
```

And given we have defined a custom helper, `opt`, which gets properties from the `assemble.options` object and returns them:

```js
module.exports.register = register = function(Handlebars, options) {

  Handlebars.registerHelper('opt', function(key) {
    return options[key] || '';
  });

};
```

We can now user our helper in a Handlebars template like this:

``` html
<div>Version: v{{opt 'version'}}</div>
```

And the output would be:

``` html
<div>Version: v0.1.0</div>
```





---

_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
