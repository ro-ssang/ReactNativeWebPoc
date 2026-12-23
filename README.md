# ReactNativeWebPoc

React Native 앱 코드를 웹에서도 실행할 수 있는지 확인한 PoC입니다. `react-native-web`과 Webpack으로 웹 번들을 구성했습니다.

관련 글: [React Native로 모바일과 웹을 한번에 개발하기](https://rosa520.tistory.com/22)

## 구성

- 모바일: `App.tsx`, `index.js`
- 웹: `App.web.js`, `index.web.js`, `webpack.config.js`

## 실행

Node.js 18 이상이 필요합니다.

```bash
npm install
```

### 웹

```bash
npm run start:web
```

### 모바일

Metro를 먼저 실행합니다.

```bash
npm start
```

다른 터미널에서 Android 또는 iOS를 실행합니다.

```bash
npm run android
# 또는
npm run ios
```
