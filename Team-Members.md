# Team Members

## 이상현
* Role: Team Leader
* Position: Front-End
* Stack: 
  * JavaScript, TypeScript, Styled-Components, React, React Hooks, Redux, React-Redux, React Router, HTML, Axios, react-beautiful-dnd, React-Transition-Group
* Works:
  1. SR(Team)
      * Figma를 사용하여 UI Design
      * Miro를 사용하여 Flow Chart 작성
      * DB Schema 설계
      * API 문서 작성
  2. React, Redux를 사용하여 Component Structure 설계 및 환경 세팅
      * Redux Store 환경 설정
      * 각 페이지별 React Container Component 구현
  3. React Hooks를 사용하여 자동으로 화면 구현되게 하는 기능 추가
      * setInerval 사용하여 반복적으로 state 변경
      * State 변경에 따라서 일련의 연속 동작으로 화면 구현
  4. React Hooks를 사용하여 Redux Store의 값의 변경에 따라 작동하는 Carousel 기능 구현
  5. drag-n-drop의 동작에 따른 Redux Store 상태 변경 기능 추가
  6. Redux Thunk 미들웨어를 사용하여 자동 token 재발급 로직 구현
  7. Local Storage를 활용하여 Login상태 유지
<br><br>

## 우현호
* Role: Team Member
* Position: Front-End
* Stack:
  * HTML, JavaScript, TypeScript, React, React-Hooks, Styled-Components, Redux, React Redux, React Router, axios, react-beautiful-dnd, React-Transition-Group
* Works:
  1. Root Page
      * 처음 이용하는 유적들을 위한 튜토리얼 방식으로 구현
      * 각 페이지 별로 설명을 애니메이션 효과를 넣어서 구현
  2. SideBar
      * Sidebar 를 만들어 원하는 페이지로 쉽게 이동할 수 있게 구현
      * 상황에 따라 유저가 Sidebar를 집어넣거나 뺄 수 있게 애니메이션 구현
  3. Dashboard Page
      * 운동 부위 별, 기구 별 카테고리를 만들어 유저가 원하는 목록만 볼 수 있게 필터 구현
  4. Create Routine Page
      * 유저가 저장한 카드를 실행 할 수 있도록 카드를 다른 영역으로 drag & drop 할 수 있게 기능 구현
  5. 전반적인 디자인
      * Styled-Components 를 이용한 전반적인 디자인 구현
<br><br>

## 장민우
* Role: Team Member
* Position: Back-End
* Stacks:
  * NodeJS, CommonJS, Express, Axios, JWT, bcrypt, MySQL, Sequelize, AWS(RDS, EC2, S3, Route 53, Load balancer), Styled-component
* Works:
  1. 공동작업
      * DB Schema 구성
      * API 문서 작성
      * MVC 패턴 적용 및 라우터 분리
      * dotenv 를 이용한 환경 변수 설정
      * sequelize 구성 및 작성
  2. 배포 (AWS)
      * EC2 배포 후 RDS와 연결
      * Route53: DNS 서버와 ELB 등록 후 https 배포
  3. API 구현
      1. Users
          * oAuth - kakao, github 로그인 연동
          * 회원탈퇴 - 해당 유저의 모든 데이터 삭제
          * 회원가입 - 가입정보 DB에 저장 후 access token 과 refresh token 발급
      2. Main
          * 사이트에서 추천하는 운동 루틴을 제공하는 기능
          * 원하는 운동카드를 검색할 수 있는 기능
          * 선택한 카테고리에 알맞은 운동카드 발급
          * 모든 운동카드 발급
      3. Myroutine
          * 루틴안에 선택한 운동 목록들을 저장하는 기능
          * 선택한 운동카드 또는 루틴을 삭제하는 기능
<br><br>

## 김란영
* Role: Team Member
* Position: Back-End
* Stacks:
  * NodeJS, CommonJS, Express, Axios, JWT, bcrypt, MySQL, Sequelize, AWS
* Works:
  1. 공동작업
      * DB Schema 구성
      * API 문서 작성
      * MVC 패턴 적용 및 라우터 분리
      * dotenv를 이용한 환경 변수 설정
      * sequelize 구성 및 작성
  2. API 구현
      1. User
         * 토큰 인증 구현 - Token에 유저의 정보를 담아 거의 모든 서비스에 Token에 담겨있는 유저정보 활용하도록 구현
         * 로그인 - DB에 담겨있는 유저 Email과 Password 확인 후 AccessToken과 RefreshToken 발급
         * 로그아웃 - Token과 DB에 담겨있는 유저 정보 매칭 후 AccessToken과 RefreshToken 초기화
         * 회원정보 - 유저정보 일치 확인 후 회원정보 수정(비밀번호는 bcrypt를 사용하여 암호화)
         * oAuth - 구글 소셜 로그인 구현
      2. Myroutine
         * 운동 저장 - 유저가 선택한 운동 저장하는 기능
         * 운동 삭제 - 유저가 선택한 운동 삭제하는 기능
  3. Design
      * 로고 디자인
      * 로그인 페이지 배너 디자인
