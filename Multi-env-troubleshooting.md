They must all be at the same path. so if you specify `{ path: 'bob'}`, your environment-specific variables must be at `bob.development`, `bob.test`, and `bob.production`. The environment-specific variables always overwrite the default values in your `.env`. If you omit one of these 3, then it won't be included but hopefully you have the default values.

Maybe even try setting your path config as `{ path: 'ios/.env' }`, then let us know if this works.

Look at the [react native CLI documentation](https://github.com/react-native-community/cli/blob/master/docs/commands.md) for more on how to set it to the various Babel/Node environments.

Are you using Expo? There may be better info [on the expo-specific page](https://docs.expo.io/guides/environment-variables/)