# The "assemble" task

First, `npm install grunt assemble`

Then add `grunt.loadNpmTasks('assemble');` to your gruntfile.

If you haven't used [Grunt](http://gruntjs.com/) before, be sure to check out the [Getting Started](http://gruntjs.com/getting-started) guide, as it explains how to create a [Gruntfile](http://gruntjs.com/sample-gruntfile) as well as install and use Grunt plugins. Once you're familiar with that process, you may install this plugin with this command:

```js
assemble: {
  options: {
    assets: "path/to/assets",
    data:   "path/to/config.json"
  },
  project: {
    options: {
      layout: "path/to/default-layout.mustache",
      partials: "path/to/partials/**/*.mustache"
    },
    files: {
      'dest': "path/to/pages/**/*.mustache"
      ]
    }
  }
}
grunt.loadNpmTasks('assemble');
```


---
_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
