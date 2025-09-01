Expo/React Native Clock App
A minor clone of the iOS clock app, built with Expo.

The primary goal of this app is to serve as an example of how to build a multi-theme React Native app.

Features
A functioning stopwatch with lap tracking

Uses system preferred color scheme

User customizable theme with memory of preference between sessions

Themed React Navigation v6

Platform Examples
iOS
Android
Web
Install
Pre-requisite: You'll need Expo installed on your machine.

Clone the repository:

bash
git clone https://github.com/ReactNativeSchool/expo-clock-app.git
Install dependencies:

bash
yarn install
or

bash
npm install
Running the App
iOS:

bash
yarn ios
or

bash
npm run ios
Android:

bash
yarn android
or

bash
npm run android
Web:

bash
yarn web
or

bash
npm run web
Fixes & Maintenance Notes
This fork contains fixes for:

Resolved version mismatches of Expo SDK, React Native, and Metro bundler.

Removed manual installations of incompatible metro packages, relying on Expo-managed versions.

Updated dependencies to versions compatible with Expo SDK 53.

Use expo install for managing dependencies to ensure correct versions.

Always commit lock files (package-lock.json / yarn.lock) for consistent installs.

Clear Metro cache regularly during development with:

bash
npx expo start -c