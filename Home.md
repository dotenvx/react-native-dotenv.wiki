Welcome to the react-native-dotenv wiki!

## Docs TODOs

* make sure to add metro (I dont remember why)
```javascript
module.exports = {
  "presets": ["module:metro-react-native-babel-preset"],
  "plugins": [
    ["module:react-native-dotenv"]
  ]
}
```

* remove gitter
* recommend expo dotenv
* change how typescript types file is described
* for typescript, set moduleName to `react-native-dotenv`, clear cache
* `jest --no-cache`
* encourage people to use `NODE_ENV` instead of `APP_ENV`
* add windows instructions for `APP_ENV=`
* error if people use `APP_ENV=production` or `APP_ENV=development`
* `npm start -- --reset-cache`
* fix dotenv-vault issue [![dotenv-vault](https://badge.dotenv.org/works-with.svg?r=1)](https://www.dotenv.org/r/github.com/dotenv-org/dotenv-vault?r=1)
* is there a way to automatically install as babel plugin not preset?
* is there a way to automatically install as devDependency not regular dependency?
* encourage `babel.config.js` vs `.babelrc`

## Publishing

[Version bump](https://cloudfour.com/thinks/how-to-publish-an-updated-version-of-an-npm-package/)