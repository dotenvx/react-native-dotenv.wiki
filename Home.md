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
* If using `APP_ENV`, do not use typical dotenv-flow (development, production) and delete your `.env.development` and `.env.production`

## Publishing

[Version bump](https://cloudfour.com/thinks/how-to-publish-an-updated-version-of-an-npm-package/)