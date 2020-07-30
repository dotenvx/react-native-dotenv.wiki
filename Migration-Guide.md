# v0.x.x to v2.x.x

> See the [reason behind the update](./Story-of-this-repo)

## 1

Rename the import from 'react-native-dotenv' to '@env':

Before:

```javascript
import {API_URL, API_TOKEN} from 'react-native-dotenv'
```

After:

```javascript
import {API_URL, API_TOKEN} from '@env'
```

## 2

Make sure to add `module:react-native-dotenv` to the list of babel plugins from the list of presets

```js
module.exports = {
  presets: ["module:metro-react-native-babel-preset"],
  plugins: [
    "module:react-native-dotenv",
  ...
  ]
};
```

