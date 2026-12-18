# Tripboard for iOS

The iOS shell of [Tripboard](https://tripboard.impulsera.app), a shared trip planner for groups of friends.
It is a [Capacitor](https://capacitorjs.com) app: `dist/native` is the built web app, `apps/ios` is the Xcode project.
The server and the web sources live in a private repository; this one is generated from it for cloud builds.

Privacy: https://tripboard.impulsera.app/privacy · Support: https://tripboard.impulsera.app/support

Build: `npm install && npx cap sync ios`, then open `apps/ios/App/App.xcodeproj` in Xcode.
