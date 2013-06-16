## Collections

By default, Assemble offers the following built-in collections:

| **Collection** | **Collection item** | **Description**                |
| -------------- | ------------------- | ------------------------------ |
| `tags`         | `tag`               | todo...|
| `categories`   | `category`          | todo...|
| `pages`        | `page`              | todo...|



### Custom collections

Collections can be specified in the options of a task or target:

```js
assemble: {
  options: {
    collections: ['archives', 'posts']
  }
}
```

And then in the YAML front matter of a page:

```yaml
---
archives:
  - 2013
  - May
  - 12
---
```




### Excluding Pages

Pages can be excluded from a "collection" by adding `published: false` to the YAML front-matter of that page.


---
_This file was generated using [Grunt.js](https://gruntjs.com) and [Assemble](https://github.com/assemble/assemble) on 06/16/2013._
