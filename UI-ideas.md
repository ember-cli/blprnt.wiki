```js
// my-addon/blueprints/foo/index.js

module.exports = require('ember-cli-blueprints/base').extend({
  // ...
  ui: {
     beforeWrite: function (options) {
        options.ui.writeLine('About to write to ' + options.project.name);
     }
  }
});
```