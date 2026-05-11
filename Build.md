Releases are tagged in the tree as X.Y (e.g., 66.1). Generally speaking, these tags are more stable than master.

1. Install and setup the Flutter SDK properly
   - https://flutter.dev/docs/get-started/install
   - Check the table below to see which Flutter version is required
2. Get your Google Map API Key
   - https://developers.google.com/maps/documentation/android-sdk/get-api-key

## Flutter version used
The latest Flutter release may not always work, the following table lists the release we used to build the app and is thus guaranteed to work.
| App | Flutter |
| ------ | ------ |
| 89.0 | 3.38 |
| 87.0 | 3.35 |
| 77.0 | 3.29 |
| 76.0 | 3.24 |
| 69.0 | 3.22 |
| 66.0 | 3.16 |
| 60.0 | 3.7 |
| 55.0 | 3.3 |
| 46.0 | 3.0 |
| 1.0 | 2.x |

## Android
1. Add the Google Map API key to `app/android/app/src/main/AndroidManifest.xml` according to the above link

### Android Studio
2. Select 'Open' in Android Studio and pick the `app/` dir
3. Run pub get (there should be a notification telling you to do so)
4. Set the build flavor to _free_
   - **Run > Edit Configurations... > Build flavor**
5. Press the run or debug button in the toolbar with your device connected

### Command line
2. Run `flutter pub get` in the `app/` dir
3. Setup apk signing
   - This is needed if you wish to create a release build, for debug build Android Studio will create a debug key for you automatically
   - https://docs.flutter.dev/deployment/android#signing-the-app
4. Run `flutter build apk --flavor free`

## iOS
Stay tuned...

## Web
Web is no longer supported.
