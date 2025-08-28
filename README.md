1. react 설치하기
- https://ko.legacy.reactjs.org/ : 시작할 때 참조하는 react 라이브러리 사이트입니다.
- https://ko.legacy.reactjs.org/docs/create-a-new-react-app.html#create-react-app

- https://nodejs.org/ko/download Node.js 다운로드(v20.19.4 (LTS))를 선택해서 다운로드 하기
- Node.js 확인 방법 : CDM(명령 프롬프트) 프로그램 선택 > C:\Users\302-12>npm –v (npm 버전 확인 명령어) : 10.8.2 / C:\Users\302-12>npx –v(npx 버전 확인 명렁어) : 10.8.2 > 완료
- npm : 패키지를 설치하고 관리하는 명령어(자주 쓰는 명령어를 다운받아서 쓸 때 사용)
- npx : 패키지를 임시로 실행하는 도구(명령어를 다운받지 않고 온라인 상에서 실행)
- 
npx create-react-app my-app
cd my-app
npm start
create-react-app 설치 : (비주얼 스크립트 코드 내부 터미널에서 명령어 입력) npm install –g create-react-app > npx create-react-app my-app > cd my-app > npm start
※ create-react-app 안될 때는 Node.js 다운로드(v20.19.4 (LTS))를 확인 
   제어판 > 프로그램 삭제 > Node.js 삭제 후 재부팅
▶ 현재 폴더에 생성할 때에는 npx create-react-app .(현재 위치 의미)로 작성

- node_modules : 프로젝트에서 사용하는 외부 라이브러리와 모듈이 들어있는 저장소
 > 용량이 크기 때문에 보통 삭제 후 전송, 이후에 npm i로 재설치
- public : 이 폴더는 웹 애플리케이션의 루트 폴더, html 파일, 이미지 파일, 파비콘 파일과 같은 리소스 파일을 가지고 있다.
- src : 모든 소스 코드를 포함하고 있는 폴더
- App.js : 이 파일은 리액트 애플리케이션의 최강위 컴포넌트인 “App” 컴퍼넌트를 정의한 파일입니다.
- package.json : 프로젝트의 이름, 버전, 필요한 패키지들, 스크립트 등의 정보를 저장한 파일입니다.