# 주요 사용 기술

## React-Native

React Native는 Facebook에서 개발한 오픈 소스 모바일 애플리케이션 프레임워크입니다. React Native는 JavaScript와 React 기술을 활용하여 iOS, Android 및 웹용 모바일 앱을 개발할 수 있습니다. React Native는 네이티브 앱과 비슷한 성능과 사용자 경험을 제공하며, 코드 재사용성과 개발 생산성을 높입니다. React Native는 기본적으로 네이티브 컴포넌트와 JavaScript 로직을 조합하여 작동하며, 네이티브 코드와 통신하기 위한 통합 레이어를 제공합니다. 이러한 방식으로, React Native는 네이티브 앱과 동일한 성능을 제공하면서도, 코드 작성을 단순화하고 다양한 모바일 플랫폼에서 애플리케이션을 쉽게 배포할 수 있도록 합니다.

## Typescript

TypeScript는 Microsoft에서 개발한 오픈 소스 프로그래밍 언어로, JavaScript의 상위 집합 언어입니다. TypeScript는 정적 타입 검사와 클래스 기반 객체지향 프로그래밍 등의 기능을 제공하여, JavaScript의 한계를 보완합니다.

주요 특징으로는, 타입 추론 기능을 통해 변수의 타입을 자동으로 결정하거나, 개발자가 직접 타입을 명시할 수 있습니다. 이를 통해 개발자는 코드 작성 시점에서 미리 타입 에러를 확인하고 디버깅할 수 있습니다.

또한 TypeScript는 ES6(ECMAScript 2015)와 ES7(ECMAScript 2016)의 새로운 기능을 지원하며, 강력한 객체지향 프로그래밍 기능을 제공합니다. 이러한 기능들은 코드의 가독성, 유지보수성, 확장성을 향상시키며, 프로젝트의 생산성을 높이는 데에 큰 도움을 줍니다.

TypeScript는 대규모 프로젝트의 복잡성을 관리하기 위한 툴링과 커뮤니티 지원도 강화되어 있습니다. 이러한 이유로, Angular, React, Vue.js 등의 프론트엔드 프레임워크에서 기본적으로 사용되고 있습니다. TypeScript는 자바스크립트의 한계를 보완하고, 개발자들이 더욱 효과적으로 프로젝트를 관리할 수 있도록 도와줍니다.

## Globalization

국제화 기능 적용을 위해 3가지의 라이브러리를 검토하였습니다.
- [react-native-international](https://github.com/hinex/react-native-international)
  > 깃허브 Star 수 낮음.
  > Typescript 지원 안됨.
  > 리소스 파일 1 Level 키만 지원됨.
- [React Intl](https://www.npmjs.com/package/react-intl)
  > <FormattedMessage /> 형태로 사용해야 하므로 소스 코드가 길어지고 사용 불편.
  > 별도의 언어 세팅 저장소 사용 불편.(localStorage)
- [react-18next](https://github.com/i18next/i18next)
  > 가장 많이 사용하고 레퍼런스 많으며, Typescript 지원하고 사용법도 간편함.

react-18next 설치

```bash
// javascript for react
npm install react-i18next i18next

// typescript for react
npm install react-i18next @types/react-i18next i18next @types/i18next
```

/localization/i18n.tsx

```jsx
import i18n from 'i18next';
import {initReactI18next} from 'react-i18next';

import TranslationEn from './en.json';
import TranslationKo from './ko.json';

const resource = {
  en: {
    translations: TranslationEn,
  },
  ko: {
    translations: TranslationKo,
  },
};

i18n.use(initReactI18next).init({
  compatibilityJSON: 'v3',
  resources: resource,
  // 초기 설정 언어
  lng: 'ko',
  fallbackLng: 'ko',
  debug: true,
  defaultNS: 'translations',
  ns: 'translations',
  //keySeparator: false,
  interpolation: {
    escapeValue: false,
  },
});

export default i18n;
```

리소스 파일 localization/en.json 및 localization/ko.json 생성

```json
// en.json
{
  "title": "Simple to do app",
  "add_placeholder": "Add items",
	"button":{
		"save" : "Save",
		"add": "Add"
	}
}

// ko.json
{
  "title": "심플 할 일 앱",
  "add": "추가",
	"button":{
		"save" : "저장",
		"add": "추가"
	}
}
```

index.js 에서 임포트

```tsx
import {AppRegistry} from 'react-native';

import App from './App';
import {name as appName} from './app.json';
import './localization/i18n';

AppRegistry.registerComponent(appName, () => App);
```

컴포넌트에서 사용 방법

```tsx
import {useTranslation} from 'react-i18next';
...
const {t} = useTranslation();
...
<Text>{t('button.add')}</Text>
```

언어 변경 방법

```jsx
import {useTranslation} from 'react-i18next';
...
const {t, i18n} = useTranslation();
...
i18n.changeLanguage('ko');
```

기본 값 지정 방법 - key에 해당하는 리소스가 존재하지 않으면 기본값이 출력됨.

```jsx
<Text>{t('title', '기본값')}</Text>
```

Formatting 방법

```jsx
// ko.json
{
  "title": "심플 {{str}} 앱 ",
}

<Text>{t('title', '기본값', {str:'할 일'})}</Text>
```

## Recoil 

Recoil은 Facebook에서 개발한 오픈 소스 상태 관리 라이브러리로, React 애플리케이션에서 사용할 수 있습니다. React의 Context API와 Hooks를 사용하여, 복잡한 애플리케이션의 상태를 관리할 수 있습니다.

Recoil의 가장 큰 특징은, 상태의 원자성을 보장하기 위한 아토믹(atomic) 상태 관리입니다. 즉, 여러 개의 상태 변경이 동시에 일어나더라도, 모든 상태 변경이 완료될 때까지 다른 컴포넌트에서 상태를 읽지 못하도록 보장합니다. 이러한 기능은 Redux의 액션과 리듀서 구조를 대체할 수 있습니다.

또한 Recoil은 상태의 중앙 집중화를 최소화하며, 지연 로딩과 같은 비동기 처리를 쉽게 구현할 수 있도록 도와줍니다. Recoil은 간단한 API를 제공하며, 대규모 애플리케이션에서도 유지보수하기 쉽습니다.

Recoil은 React의 생태계와 완전히 통합되어 있으며, 다양한 기능을 활용할 수 있습니다. 이러한 이유로, React 애플리케이션에서 상태 관리를 할 때, Redux나 MobX 대신 Recoil을 사용하는 경우가 늘어나고 있습니다.

사용법도 매운 간단합니다.
우선 최상단 컴포넌트를 <RecoilRoot>로 감싸 줍니다.

/App.tsx
```tsx
import React from 'react';
import {RecoilRoot} from 'recoil';
import AppStack from './screens/AppStack';

function App() {
  return (
    <RecoilRoot>
      <NavigationContainer>
        <AppStack />
      </NavigationContainer>
    </RecoilRoot>
  );
}
```

Atom을 선언합니다.

/recoil/authInfoAtom.tsx
```tsx
import {atom} from 'recoil';

export interface authInfoProps {
  u_id: string;
  u_nickname: string;
  u_group: string;
  u_lang: string;
  u_photoUrl: string | {} | null;
  u_fcmToken: string;
}

export const authInfoDefault: authInfoProps = {
  u_id: '',
  u_nickname: '',
  u_group: '',
  u_lang: '',
  u_photoUrl: '',
  u_fcmToken: '',
};

export const authInfoState = atom<authInfoProps>({
  key: 'authInfo',
  default: authInfoDefault,
});
```

각 페이지에서는 useState 와 유사한 스타일로 값을 가져오거나 변경할 수 있습니다.

/SettingScreen.tsx
```tsx
function SettingScreen() {
  const {t, i18n} = useTranslation();
  const [authInfo, setAuthInfo] = useRecoilState<authInfoProps>(authInfoState);
  const onLogout = () => {
    setAuthInfo(authInfoDefault);
  };

  const setLanguage = (lang: string) => {
    const updatedInfo = {...authInfo, u_lang: lang};
    createUser(updatedInfo);
    setAuthInfo(updatedInfo);
    i18n.changeLanguage(lang);
    AsyncStorage.setItem('@language', lang);
    moment.locale(lang);
  };
...
}
```

자세한 내용은 아래의 Getting Started 문서를 참고 하시기 바랍니다.
[Recoil Getting Started](https://recoiljs.org/docs/introduction/getting-started/)

## Firebase

