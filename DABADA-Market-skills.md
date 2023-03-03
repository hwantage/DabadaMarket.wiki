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

사용법도 매우 간단합니다.
우선 최상단 컴포넌트를 `<RecoilRoot>`로 감싸 줍니다.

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

Firebase는 Google에서 제공하는 모바일 및 웹 애플리케이션 개발을 위한 백엔드 서비스 플랫폼입니다. 개발자들이 서버를 구축하거나 관리하지 않고도 사용자 인증, 데이터베이스, 스토리지, 호스팅, 클라우드 함수 등의 기능을 제공하여 개발 생산성을 높일 수 있습니다.

Firebase의 주요 기능은 다음과 같습니다.

사용자 인증: Firebase Authentication을 사용하여 간편하게 사용자 인증을 구현할 수 있습니다. 이메일/비밀번호, Google, Facebook, Twitter, GitHub 등의 인증 방식을 지원합니다.

실시간 데이터베이스: Firebase Realtime Database는 실시간으로 데이터를 동기화하는 NoSQL 데이터베이스입니다. 데이터를 JSON 형식으로 저장하며, 서버와 클라이언트 간의 빠른 데이터 통신을 지원합니다.

스토리지: Firebase Storage는 사용자가 업로드한 파일을 클라우드에 안전하게 저장할 수 있는 서비스입니다. 파일은 Google Cloud Storage에 저장됩니다.

호스팅: Firebase Hosting을 사용하여 정적 웹 페이지를 쉽게 호스팅할 수 있습니다. HTTPS를 자동으로 제공하며, 글로벌 CDN을 지원하여 빠른 전송 속도를 보장합니다.

클라우드 함수: Firebase Cloud Functions은 서버를 구축하지 않고도 백그라운드에서 실행되는 JavaScript 함수를 만들 수 있습니다. 이를 통해 비동기 처리, 알림 전송 등 다양한 기능을 구현할 수 있습니다.

Firebase는 서버를 구축하지 않고도 다양한 백엔드 기능을 쉽게 구현할 수 있으며, 높은 가용성과 확장성을 보장합니다. 이러한 이유로 Firebase는 모바일 및 웹 애플리케이션 개발에서 매우 인기 있는 서비스입니다.


▶Firestore database 사용 하기전 고려 사항
1. 느리다.

> 아직 대량의 데이터가 쌓인 상황이 아니지만 빠르진 않은 것 같습니다.

2. 1개의 문서는 1초에 1번만 수정할 수 있다.

> 특정 게시글에 좋아요를 여러 사람이 동시에 눌러서 1초에 카운트가 10개씩 늘어나야 된다고 하면 firestore는 부적절합니다. 
> 같은 문서는 1초에 1명만 수정이 가능하기 때문입니다. 그래서 분산 카운터를 사용하라고 가이드 하고 있습니다.
> 참고 : https://firebase.google.com/docs/firestore/solutions/counters

3. 과금의 기준 중 read는 횟수가 아니라 건수다.

> 일일 50,000이 무료이고 이후로 100k 당 0.06달러가 과금됩니다.

> 50,000은 건수입니다. 1회 조회로 50,000건을 조회 하더라도 Read 5만으로 카운트 되어 무료 사용량이 초과 됩니다.

4. 페이징/카운트 제공 기능을 제공하지 말아야 한다.

> 문서 개수를 카운트 하기 위해 count 로직을 구현하게 되면 과금 폭탄이 발생할 수 있습니다. 예를 들어 1만건의 문서가 존재한다면 카운트 하는 순간 Read 오퍼레이션이 1만번 발생하게 됩니다. 따라서 게시물의 리스트 구현은 더보기 형태로 제공해야 하며 전체 카운트를 문서 개수를 실시간으로 파악하도록 코드를 구성하면 안됩니다.

> 참고 : https://firebase.google.com/docs/firestore/query-data/query-cursors?hl=ko

5. Like 검색이 되지 않습니다.

> SQL 쿼리에서 매우 쉽게 구현이 가능한 Like 검색은 지원하지 않습니다. 시작 단어가 일치하는 검색만 가능합니다. 따라서 like 검색을 위해서는 array-contains-any 키워드를 사용하는 형태로 코드를 고려해야 합니다.

6. where 조건에 대한 제약 사항.

> 공식 문서의 내용입니다.

> Firestore는 논리적 OR 쿼리를 제한적으로 지원합니다. 

> [in 및 array-contains-any](https://cloud.google.com/firestore/docs/query-data/queries?hl=ko#in_and_array-contains-any) 연산자는 단일 필드에서 **최대 10개의 동등(==) 또는 array-contains 조건의 논리적 OR을 지원**합니다. 

> 다른 경우에는 각 OR 조건에 해당하는 별도의 쿼리를 만들고 앱에서 쿼리 결과를 병합합니다.

> 복합 쿼리에서 범위(<, <=, >, >=)와 같지 않음(!=, not-in) 비교는 모두 동일한 필드에서 필터링되어야 합니다.

> **쿼리당 array-contains 절을 최대 1개 사용할 수 있습니다.** 

> **array-contains와 array-contains-any를 결합할 수 없습니다.**

> **쿼리당 in, not-in, array-contains-any 절을 최대 하나만 사용할 수 있습니다.** 

> 동일한 쿼리에서 in, not-in, array-contains-any를 결합할 수 없습니다.

> **등호(==) 또는 in 절에 포함된 필드를 기준으로 쿼리를 정렬할 수 없습니다.**

> 쿼리에서 필터, 정렬 순서, 상위 문서 경로(하위 컬렉션은 1, 루트 컬렉션은 0)의 합이 100을 초과할 수 없습니다.

결론적으로 다시 만들라고 하면 Firestore Database는 사용하지 않는 것이 정신건강에 이롭습니다. Authentication 기능과 FCM 기능은 쉽고 강력하기 때문에 사용을 권장합니다.