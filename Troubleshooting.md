# tailwind props 에러

- tailwind의 jit을 사용하여 props로 받은 스타일을 사용한다 하여도 빌드타임에 tailwind가 해석할 수 없을 경우 스타일이 적용되지 않는다.
- 인라인 스타일을 사용하거나 분기처리가 가능한 경우 jsx의 분기처리 구문을 통해서 스타일을 구분하는 것이 좋다.  

# 레이아웃 재사용
- 공통적으로 사용되는 컴포넌트들이 있어 코드가 중복되는 부분이 보였다.
```javascript
import { ReactNode } from 'react';
import Header from '../templates/header';
import Footer from '../templates/footer';

export interface LayoutProps {
  children: ReactNode;
}

export default function Layout({ children }: LayoutProps) {
  return (
    <>
      <Header />
      {children}
      <Footer />
    </>
  );
}
```
```javascript
import type { AppProps } from 'next/app';
import 'normalize.css';
import '@/styles/globals.css';
import Layout from '@/components/layout';

export default function App({ Component, pageProps }: AppProps) {
  return (
    <Layout>
      <Component {...pageProps} />
    </Layout>
  );
}
```

- 모든 페이지에서 공통 레이아웃(header, footer)을 사용할 경우 위와같이 layout 컴포넌트를 생성 후 NextJS의 _app.tsx에 적용하여 사용하는 것이 재사용 측면에서 유용하다.
  
# 키보드 검색 최적화
- 키보드를 주로 사용하는 유저를 위해 ArrowUp, ArrowDown을 하였을 때 focus가 검색한 item에 맞춰지게 최적화를 진행하였다.
- 분기처리를 조건문으로 했을 경우 유지보수가 복잡해질 것이라 생각되어 아래와 같이 keyEvent 함수를 만들어 가독성을 증가시켰다.
```javascript
const keyEvent = (
  eventType: string,
  event: KeyboardEvent,
  callback: (event: KeyboardEvent) => void,
): void => {
  switch (eventType) {
    case 'ArrowUp': {
      callback(event);
      break;
    }
    case 'ArrowDown': {
      callback(event);
      break;
    }
    case 'Enter': {
      callback(event);
      break;
    }
    default:
      break;
  }
};
```
- [코드 전체보기](https://github.com/supisa-dev/html-color-names/blob/main/src/components/blocks/search/index.tsx)