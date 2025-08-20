# My Starter Monorepo

## Structure

- **apps/desktop**: Electron + React app (desktop)
- **apps/mobile**: React Native app (iOS/Android)
- **packages/ui**: Shared UI components (React/React Native)

## Getting Started

### Prerequisites

- [Yarn](https://classic.yarnpkg.com/en/docs/install/)
- [Node.js](https://nodejs.org/)
- [Xcode](https://developer.apple.com/xcode/) for iOS
- [Android Studio](https://developer.android.com/studio) for Android

### Install Dependencies

```bash
yarn install
```

### Run Desktop App

```bash
cd apps/desktop
yarn dev
yarn start
```

### Run Mobile App

```bash
cd apps/mobile
yarn ios     # for iOS
yarn android # for Android
```

### Develop Shared UI

Update `packages/ui` and consume in both `apps/desktop` and `apps/mobile`.
