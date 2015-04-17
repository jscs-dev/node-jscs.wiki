## Plugin example

You need:
```
your-package/
  package.json
  lib/index.js
  lib/presets/
    red-moo-presets.json
  lib/rules/
    your-rule.js
  lib/reporters/
    moonlight.js
```

File `./lib/index.js` (you'll find public API of [Configuration](https://github.com/jscs-dev/node-jscs/blob/master/lib/config/configuration.js) in sources):
```js
/**
 * @param {Configuration} conf
 */
module.exports = function (conf) {
  // plugin loading:
  conf.registerRule(require('./rules/your-rule.js'));
  conf.registerPreset('red-moo', require('../presets/red-moo-preset.json'));
  // not supported: conf.registerReporter('moonlight', require('./reporters/moonlight.js'));
};
```

./package.json:
```js
{
  "devDependencies": {
    "jscs": ">=1.8.0 <2.0.0"
  }
}
```

./lib/rules/your-rule.js (here you can take a look at [rules in `jscs` repo](https://github.com/jscs-dev/node-jscs/tree/master/lib/rules)):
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

./presets/red-moo-preset.json ([presets in `jscs` repo](https://github.com/jscs-dev/node-jscs/tree/master/presets)):
```json
{
  "yourRule": {
    "color": "red"
  }
}
```

./lib/reporters/moonlight.js ([Errors](https://github.com/jscs-dev/node-jscs/blob/master/lib/errors.js), [reporters](https://github.com/jscs-dev/node-jscs/tree/master/lib/reporters)):
```js
/**
 * @param {Errors[]} errorsCollection
 */
module.exports = function(errorsCollection) {
    /**
     * Formatting every error set.
     */
    errorsCollection.forEach(function(errors) {
        if (!errors.isEmpty()) {
            /**
             * Formatting every single error.
             */
            errors.getErrorList().forEach(function(error) {
                console.log(errors.explainError(error) + '\n');
            });
        }
    });
};
```

## Testing environment

If you'll will have a trouble with loading plugin in testing environment just put explicit relative path to main plugin file and all be fine:
```js
var Checker = require('jscs/lib/checker');
var checker = new Checker();
checker.configure({
  // Put here explicit path to main plugin file
  plugins: ['./lib/index.js']
});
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

Via [`--reporter` CLI option](https://github.com/jscs-dev/node-jscs#cli) you can pass your own reporter:
```
jscs --reporter=./node_modules/your-plugin-package-name/lib/reporters/moonlight.js
```