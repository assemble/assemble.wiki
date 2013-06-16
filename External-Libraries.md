# External Libraries

> The Assemble team wants to thanks the creators and contributors of these amazing libraries. Our projects are easier to maintain because of them.

## Grunt.js
Assemble wouldn't exist without Grunt.js.

TODO...

## Handlebars
TODO...

## [Handlebars Helpers][helper-lib]
Assemble mixes in more than **110 Handlebars helpers** from [helper-lib][]. Most of the helpers in [helper-lib][] can be used with any Handlebars project, but some of them were created specifically for use with Assemble.

Here are just a few examples:

* **pagename**: Returns the full-name of a given file. Usage: `{{filename "docs/toc.md"}}` would return: `toc.md`. 
* **basename**: Returns the basename of a given file. Usage: `{{basename "docs/toc.md"}}` would return: `toc` 
* **relative**: Returns the derived relative path from file A to file B. Usage: `{{relative "file/a" "file/b"}}`. This can also be used with the `page` and `pages` variables.
* **markdown**: Markdown block helper enables writing markdown inside HTML and then renders the markdown as HTML inline with the rest of the page. Usage: `{{#markdown}}{{/markdown}}`
* **md**: Markdown helper used to read in a file and inject the rendered markdown into the HTML. Usage: `{{md 'file/to/include.md'}}`
* **embed**: Embeds code from an external file as preformatted text. The first parameter (required) takes a path to the file you want to embed. The second parameter (optional) allows forcing syntax highlighting for a specific language. Usage: `{{embed 'path/to/file.js'}}` or `{{embed 'path/to/file.hbs' 'html'}}`

Visit the [[Helpers]] page to learn more about helpers made specifically for Assemble, or visit [helper-lib][] to see the comprehensive list.


## [Lo-Dash Methods](http://lodash.com/)
The [Lo-Dash](http://lodash.com/) library, exposed by Grunt.js, offers a number of powerful object, array, function, and collections utility methods (and more). Visit the [Grunt.js docs](http://gruntjs.com/) to learn more about using Lo-Dash templates with Grunt.js.


## [Underscore String](https://github.com/epeli/underscore.string)
The Underscore.string library offers dozens of really useful string utility methods. From the [Grunt.js docs](http://gruntjs.com/api/grunt.util#grunt.util._): "Note that Underscore.string is mixed into grunt.util._ but is also available as grunt.util._.str for methods that conflict with existing Lo-Dash methods." Please [visit the Grunt.js documentation](http://gruntjs.com/api/grunt.util#grunt.util._) to learn more. 

Here is a preview of the methods available from [Underscore.string](https://github.com/epeli/underscore.string):

``` js
<%= _.capitalize(title) %> 
<%= _.humanize(title) %>
<%= _.numberFormat(123456789.123, 5, '.', ',') %> => "123,456,789.12300"
<%= _.clean(' foo    bar   ') %> => 'foo bar'
<%= _.unescapeHTML('&lt;div&gt;Blah blah blah&lt;/div&gt;') %> => '<div>Blah blah blah</div>'
```

Visit [Underscore.string](https://github.com/epeli/underscore.string) to learn more.


## [marked]()
TODO...


## [js-yaml]()
TODO...


[helper-lib]: https://github.com/assemble/helper-lib "A large collection of useful handlebars helpers."

---

_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
