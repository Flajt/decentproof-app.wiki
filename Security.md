As security is paramount to this project I will explain my attempts to secure everything. All feedback from professionals is appreciated!

## Device Integrity

Rooted or jailbroken devices prevent quite a challenge for app security. To prevent this from happening, the app uses: [AppCheck](https://firebase.google.com/products/app-check) which is build on SafetyNet, AppAttest and DeviceCeck (the first is for android everything else for IOS). <br>
The first time you use the app, the device attempts to get verified and use this verification to get an API key from the backend. If it fails, it won't get the key and in turn wouldn't be able to sign things. 

## API access

Securing the API without accounts is quite challenging. This lead me to be using API keys. The backend will generate API keys which are used to access the signature functionality of the app. Without it you can't sign anything. To prevent hacking or leaking to make the whole project useless, keys will be rotated every two weeks with the last key being usable for one additional week. The checks for new keys happen at random (50% chance that the app will check for a new key). This is to prevent thousands of users trying to get a new key at the same key and overwhelm the backend with requests.

## API Keys

The keys are stored on the device with the help of KeyChain and encrypted Shared preferences. For this the [flutter_secure_storag](https://pub.dev/packages/flutter_secure_storage) package is used. In the backend the keys are stored via [Deta Base](https://docs.deta.sh/docs/base/about/)

## Firebase and Private Key
The firebase and Private Key are stored on [Deta Drive](https://docs.deta.sh/docs/drive/about), which is encrypted at rest. Currently I'm also considering rotating signature keys to prevent issues in case of a hack or leak.

