# YAML 

### YAML front matter 

[YAML Front-Matter](https://github.com/mojombo/jekyll/wiki/YAML-Front-Matter) was made popular by Jekyll, the "blog-aware, static site generator" that powers GitHub Pages.

1. Optional YAML front-matter is optionally used at the beginning of a page to define metadata for the page's content. In order for YAML front-matter to be processed, it _must be the first thing at the top of the page_, and it must be "wrapped" properly using three dashes above (`---`) and three below (`---`).

**More information**

* Visit [http://www.yaml.org/](http://www.yaml.org/)
* Go to assemble's wiki page on [[YAML front matter]] 
* See some great usage examples in assemble's [YAML test files](https://assemble/assemble/test/actual/yaml):


## External Libs

Assemble uses [js-yaml][] for parsing and stringifying YAML data. 


### [js-yaml][] options

_THESE OPTIONS ARE BEING REWORKED AND MAY NOT BE AVAILABLE AT TIME OF READING. IF YOU HAVE QUESTIONS, PLEASE FEEL FREE TO CREATE AN ISSUE_.

The following options may be defined in `assemble.options` at the task or target level:

#### filename
Type: `String`
Default: `null`

String to be used as a file path in error/warning messages.

#### strict
Type: `Boolean`
Default: `false`

Forces the loader to throw errors instead of warnings.

#### schema
Type: `String`
Default: `DEFAULT_SCHEMA`

Specifies a schema to use.

Visit the [js-yaml][] repo for more information.

[js-yaml]: https://github.com/nodeca/js-yaml


---
_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
