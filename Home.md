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

Use dev dependency unless building a babel library.

Clear using `yarn start --clear`

rm -rf .expo/web/cache

## Publishing

[Version bump](https://cloudfour.com/thinks/how-to-publish-an-updated-version-of-an-npm-package/)