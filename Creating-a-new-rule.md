This is a new contributors guide to writing new rules and submitting as contributions to JSCS:

* `lib/rules` has rules with hyphen separated file names. For Example: `disallow-anonymous-functions.js`. Each rule is accompanied by JS doc style documentation.
* `test/specs/rules` contains tests for the rule, one per file.
* `node-jscs` uses mocha to run its tests.
* To test out your new rule, type `npm test` and make sure there are no errors with the tests you wrote.