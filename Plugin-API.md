## Plugin example

./lib/index.js:
```js
module.exports = function (conf) {
  // plugin loading: https://github.com/jscs-dev/node-jscs/blob/master/lib/config/configuration.js
  conf.registerRule(require('./rules/your-rule.js'));
  conf.registerPreset('red-moo', require('./presets/red-moo-preset.json'));
};
```

./package.json:
```js
{
  "devDependencies": {
    "jscs": ">=1.8.0 <2.0.0"
  },
  "peerDependencies": {
    "jscs": ">=1.8.0 <2.0.0"
  }
}
```

./lib/rules/your-rule.js (here you can take a look at rules in `jscs` repo):
```js
module.exports = function () {};
module.exports.prototype.getOptionName = function () {
  return 'yourRule';
};
module.exports.prototype.configure = function (options) {
  assert(options === true || typeof options === 'object');
  // rule preparation and configuration
  this._options = options;
};
module.exports.prototype.check = function (file, errors) {
  // checking file
  if (this._options.color === 'red') {
    errors.add('red color', 1, 0);
  }
  file.iterate(function(node, parentNode, parentCollection) {
    if (!isValid(node)) {
      errors.add('invalid node found', node.loc.start);
    }
  });
  if (true) { // add an error
    errors.add('some error', 1, 0);
  }
};
```

./lib/preset/red-moo-preset.json
```json
{
  "yourRule": {
    "color": "red"
  }
}
```

## Using your plugin

To load plugin you should just add it to `plugins` (or add your rules to `additionalRules` before v1.8):

.jscsrc with `plugins` list
```json
{
  "plugins": ["your-plugin-package-name"],
  "yourRule": true
}
```

.jscsrc with `additionalRules` list
```json
{
  "additionalRules": ["node_modules/your-plugin-package-name/lib/rules/*.js"],
  "yourRule": true
}
```
