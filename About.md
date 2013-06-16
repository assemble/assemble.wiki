# About

> Assemble was created by Jon Schlinkert (@jonschlinkert) and Brian Woodward (@doowb) to get designers and developers on the same page.

## What you _won't_ find in Assemble

**_config.yml**

A requirement to use `_config.yml`, or `config.json`, or `config` anything. Instead, Assemble provides [[options.data|Options Data]], which enables you to use your own conventions for configuration. You can name your files however you want, or put them in whatever directory you want. It's up to you.

**Special required "_folders"**

You won't find a requirement for directories like `_layouts`, `_posts` or `_anything-else`. Assemble is Grunt.js plugin, so you have as much flexibility as you would with any other Grunt.js plugin. Your project structure is whatever you want it to be. You can put your [[layouts]], [[pages]], posts, [[partials]] or any other files wherever you want them to be. You can use an `includes` directory instead of `partials`. In fact, you could add hundreds of [[targets|Gruntfile]] in the assemble task in your Gruntfile, and use a different convention for each one if you had a reason. 

**"Blog awareness"**

Which really means "if you put your stuff in a specific folder, and you name it exactly as required, then the parser will find your pages and render them into a blog". But Assemble isn't worried about where you go, and how long you'll be out. You're a semi-responsible very bearded adult, you should be able to make your own choices. Bottom line: Assemble is "beard aware". Wait... Assemble helps you make choices about your beard. Nevermind hopefully you get the point...right?


## Learn more

* [[Options]]
* [[Variables]]
* [[Templates]]



---
_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
