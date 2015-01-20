The ui output is not necessarily something that should be in blueprint itself. Using the hooks provided by blueprint, an implementation of blueprint should be able to inject the ui through the options object. This will allow lots of flexibility for implementing the ui output.

```js
// We setup the base blueprint with all the ui output in the hooks
// ember-cli-blueprints/base/index.js
var Blueprint = require('ember-cli-blueprint');
module.exports = new Blueprint({
  // options contains ui, project, etc.
  beforeWriteFile: function (options) {
    options.ui.writeLine('About to write to ' + options.project.name);
  },
  afterWriteFile: function (options) {
    options.ui.writeLine('Wrote file to ' + options.project.name);
  }
});
```

```js
// my-addon/blueprints/foo/index.js

module.exports = require('ember-cli-blueprints/base').extend({
  // ...
});
```

Questions:
* Should we wrap the hooks in a promise/ make them promise aware like the router hooks in ember?