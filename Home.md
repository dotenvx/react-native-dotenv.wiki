Welcome to the react-native-dotenv wiki!

## Docs TODOs

* make sure to add metro
```javascript
module.exports = {
  "presets": ["module:metro-react-native-babel-preset"],
  "plugins": [
    ["module:react-native-dotenv"]
  ]
}
```
* `api.cache(false)`
* metro.config.js: `resetCache: true`
* `expo start --clear`

## Publishing

[Version bump](https://cloudfour.com/thinks/how-to-publish-an-updated-version-of-an-npm-package/)