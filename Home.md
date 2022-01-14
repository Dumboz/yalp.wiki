# 🍽 Yalp Wiki
Yalp 프로젝트 진행 일지 기록입니다.

## Team Members

|Leader|Member|Member|Member|
|------|---|---|---|
|윤석규|강희|박지영|손원재|
|[dbstjrrb12](https://github.com/dbstjrrb12)|[kheeyaa](https://github.com/kheeyaa)|[kkdd0757](https://github.com/kkdd0757)|[sonwonjae](https://github.com/sonwonjae)|

## 기술 스택 
<img alt="React" src ="https://img.shields.io/badge/React-61DAFB.svg?&style=for-the-badge&logo=React&logoColor=white"/>
<img alt="JavaScript" src ="https://img.shields.io/badge/javascript-F7DF1E.svg?&style=for-the-badge&logo=javascript&logoColor=black"/>
<img alt="Html5" src ="https://img.shields.io/badge/html5-E34F26.svg?&style=for-the-badge&logo=html5&logoColor=black"/>
<img alt="styledComponents" src ="https://img.shields.io/badge/styledComponents-DB7093.svg?&style=for-the-badge&logo=styledComponents&logoColor=white"/>
<img alt="Redux" src ="https://img.shields.io/badge/Redux-764ABC.svg?&style=for-the-badge&logo=Redux&logoColor=white"/>
<img alt="Storybook" src ="https://img.shields.io/badge/Storybook-FF4785.svg?&style=for-the-badge&logo=StoryBook&logoColor=white"/>
<img alt="SWR" src ="https://img.shields.io/badge/swr-154881.svg?&style=for-the-badge&logo=swr&logoColor=white"/>

## 프로젝트 주제
- [yelp](https://www.yelp.com/)페이지를 클론 코딩 하면서 성능을 개선합니다.

### 서비스 소개 및 분석 


### 주요 기능 소개 
1. ... 
> - 기능 설명 

2. ...
> - 기능 설명 

3. ...
> - 기능 설명 

### 역할 분배  

|이름|역할|
|---|---|
|윤석규||
|강희||
|박지영||
|손원재||


### yelp 페이지를 선택한 이유
yelp 기존의 페이지를 클론 하며 성능을 개선하면, 아래와 같은 다양한 목표를 달성하기 위한 방법을 고민해볼 수 있을 것이라 판단하여 선택하였습니다.

## 프로젝트 목표

1. 컴포넌트 단위 개발 ([분리기준](...))
> - 재사용성 
> - 관심사의 분리

2. 성능 최적화
> - code splitting
> - tree shaking
> - Module bundling
> - SEO (Web Vital & react-helmet)
> - 코드 최적화
> - Source map
> - Lazy Loading (Infinite Scroll)
> - SWR (stale-while-revalidate)

3. 웹 접근성
> - 키보드 접근성 준수 
> - WAI ARIA를 통해 스크린 리더 지원

4. API 사용
> - Google Map API
> - Yelp Backend API
> - Intersection Observer API

## 와이어프레임

- [피그마를 통한 시연](https://www.figma.com/file/c8Zc9mgNi98zb33cjk6G4K/Yalp?node-id=0%3A1)

## 컨벤션

### 1. [Commit Message에 대한 컨벤션](https://lightning-dance-fe6.notion.site/24efb4e53bd84f1cb5d093cc3a8fba0a)

> - Commit은 컴포넌트 단위/내부 함수 단위를 기준으로 남깁니다.

|commit type|설명|
|---|---|
|feat|새로운 기능을 추가|
|config|개발 환경 설정|
|fix| 버그 수정|
|style| 코드 포맷팅, 세미콜론 추가 등 코드 변경이 없는 경우|
|docs| 문서 수정|
|refactor| 코드 리펙토링|
|chore| 패키지 매니저 등 빌드 관련 설정 수정|
|test| 테스트 코드 추가|

```
[type]: [subject] - [Issue #num]

[body]
```
[type] : commit의 타입

[subject] : commit의 제목

[body] : commit의 내용

[Issue] : 이슈 연결

### 2. PR Convention
```
- Issue #13    # 평소 커밋시 사용 - 기능에 해당하는 이슈에 연결 
- Close #14    # 이슈를 닫을 때 (일반 개발 이슈)
- Fix #15    # 이슈를 닫을 때 (버그 픽스 이슈)
- Resolve #16    # 문의나 요청 사항 대응
```

### 3. Github Issues와 Projects 활용

> - Issues는 **컴포넌트 단위**로 남깁니다.
> - 컴포넌트를 생성하면서 해야할 일들을 check list 형태로 작성합니다.

### 4. MileStone (Sprint 일정) 

> - (Sprint 1) TypeScript, Redux 등 기술 습득 및 주요 컴포넌트 View 제작 완료
> - (Sprint 2) 주요 API(Yelp 등) 연동 및 컴포넌트 기능 구현 완료 
> - (Sprint 3) 성능 최적화

## 데일리 루틴

### 평일
|시간|일정|
|------|---|
|10:00 ~ 12:00|모닝 스크럼|
|12:00 ~ 13:00|점심|
|13:00 ~ 18:00|기능 구현 및 학습|
|18:00 ~ 19:00|저녁|
|19:00 ~ 22:00|코드 리뷰 및 이슈 공유|

### 주말
- 금요일 코드 리뷰 시간에 주말 동안 해결할 기술 부채를 계획합니다.

