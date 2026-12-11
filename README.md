# Gym check-in (React Native)

Lets members check in at the turnstile with their face. I put this together in TypeScript for React Native.

Member looks at the camera, turnstile gets a result in about a second.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Quick start

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Notes

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Not production code. Review the thresholds before you ship anything.
