# Yumesyosetu Mobile App

React Native mobile application for the Yumesyosetu novel creation platform.

## Overview

起床直後・夜間初回アンロックの「処理できない時間」を創作機会に変換する短編小説プラットフォームのモバイルアプリケーション。

### Core Features

- **WAKE/NIGHT Authentication**: デバイスセンサーによる起床・就寝時刻の検証
- **Voice Recording**: 音声入力による小説作成
- **AI Novel Generation**: 音声からの短編小説自動生成（800-1200字）
- **Work Management**: 作品一覧・詳細・編集機能

## Tech Stack

- **Framework**: React Native with Expo
- **Language**: TypeScript
- **Navigation**: React Navigation (Stack + Bottom Tabs)
- **State Management**: Zustand
- **HTTP Client**: Axios
- **Styling**: React Native StyleSheet

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Expo CLI
- iOS Simulator (for iOS development) or Android Emulator (for Android development)

## Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Configuration

Create a `.env` file in the project root:

```
EXPO_PUBLIC_API_URL=https://api.yumesyosetu.com
```

### 3. Start Development Server

```bash
npm start
```

This will start the Expo development server. You can then:

- Press `i` to open iOS Simulator
- Press `a` to open Android Emulator
- Scan the QR code with Expo Go app on your physical device

## Available Scripts

- `npm start` - Start Expo development server
- `npm run android` - Start on Android emulator
- `npm run ios` - Start on iOS simulator
- `npm run web` - Start web version
- `npm run lint` - Run ESLint

## Project Structure

```
yumesyosetu-mobile/
├── src/
│   ├── navigation/        # Navigation configuration
│   │   └── AppNavigator.tsx
│   ├── screens/          # Screen components
│   ├── components/       # Reusable UI components
│   ├── stores/           # Zustand state management
│   │   └── authStore.ts
│   ├── services/         # API clients and external services
│   │   └── api.ts
│   ├── utils/            # Utility functions
│   └── types/            # TypeScript type definitions
├── App.tsx               # Application entry point
└── package.json
```

## Architecture

### Navigation Structure

- **Stack Navigator**: Main navigation container
- **Bottom Tab Navigator**: Three main tabs
  - 作成 (Capture): Voice recording and novel creation
  - 作品 (Works): List of created works
  - プロフィール (Profile): User profile and settings

### State Management

Using Zustand for lightweight state management:

- `authStore`: Authentication state (user, token, login/logout)

### API Integration

Axios client with interceptors:

- Automatic Bearer token injection for authenticated requests
- Automatic logout on 401 Unauthorized responses
- Base URL configuration via environment variables

## Development Guidelines

### Code Style

- Use TypeScript for all new files
- Follow React Native best practices
- Use functional components with hooks
- Keep components small and focused

### File Naming

- Screens: `ScreenName.tsx` (PascalCase)
- Components: `ComponentName.tsx` (PascalCase)
- Utilities: `utilityName.ts` (camelCase)
- Types: `types.ts` or `typeName.types.ts`

### Git Workflow

Current branch: `feature/phase3-frontend`

Follow the branching strategy:

```bash
git checkout -b feature/your-feature-name
# Make changes
git add .
git commit -m "feat: your feature description"
git push origin feature/your-feature-name
```

## Next Steps

### Immediate Tasks (Phase 3 - Frontend)

1. ✅ React Native Project Setup
2. ⏳ センサーAPI統合 (Sensor API Integration)
3. ⏳ WAKE/NIGHT認証UI (Authentication UI)
4. ⏳ 音声録音UI (Voice Recording UI)
5. ⏳ 作品生成中UI (Work Generation UI)
6. ⏳ 作品詳細画面 (Work Detail Screen)
7. ⏳ 編集画面 (Edit Screen)

### Future Enhancements

- Unit testing with Jest
- E2E testing with Detox
- CI/CD pipeline setup
- Performance optimization
- Accessibility improvements

## Troubleshooting

### Common Issues

**Metro bundler cache issues:**

```bash
npm start -- --clear
```

**iOS pod installation issues:**

```bash
cd ios && pod install && cd ..
```

**Android build issues:**

```bash
cd android && ./gradlew clean && cd ..
```

## Resources

- [Expo Documentation](https://docs.expo.dev/)
- [React Navigation](https://reactnavigation.org/)
- [Zustand Documentation](https://github.com/pmndrs/zustand)
- [React Native Documentation](https://reactnative.dev/)

## License

Proprietary - Yumesyosetu Platform
