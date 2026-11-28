# 프로젝트 개발 지침: 이재훈·홍혜선 모바일 청첩장

## 프로젝트 개요

React 19, Vite 7, TypeScript, SCSS 기반 모바일 청첩장이다.

- 저장소: https://github.com/jaihoon33/wedding-invitation
- 기본 브랜치: `main`
- 청첩장: https://jaihoon33.github.io/wedding-invitation/
- 관리자: https://jaihoon33.github.io/wedding-invitation/admin/
- Firebase 프로젝트: `jaihoon-wedding-3964b`

청첩장 주소는 종이 청첩장의 QR코드에 사용한다.
GitHub 계정명, 저장소 이름, `/wedding-invitation/` 경로를 임의로 변경하지 않는다.

## 서비스 구조

GitHub Pages → React 청첩장
청첩장 → Firebase Web SDK → Cloud Firestore
관리자 → Firebase Authentication → 관리자 화면

원본의 Go API 서버와 SQLite는 사용하지 않는다.
별도의 상시 실행 서버 없이 운영하며 Firebase는 Spark 무료 플랜을 유지한다.

## 주요 파일

- `src/const.ts`: 결혼 정보, 연락처, 계좌, 음악, 공유 주소와 템플릿 설정
- `src/env.ts`: 환경변수와 LIVE/ARCHIVE 모드
- `src/firebase/firebase.ts`: Firebase 초기화
- `src/services/guestbookService.ts`: 방명록 데이터 처리
- `src/services/attendanceService.ts`: 참석 의사 데이터 처리
- `src/pages/AdminPage.tsx`: 관리자 로그인 및 관리 화면
- `src/App.tsx`: 청첩장 섹션 조합
- `src/index.tsx`: 관리자·기본 화면·로컬 시안 분기
- `src/images/index.ts`: 메인 및 갤러리 사진 목록
- `src/images/wedding/`: 최적화된 실제 결혼사진
- `public/preview-wedding-20261029.jpg`: 공유용 사진
- `firestore.rules`: LIVE 보안 규칙
- `firestore.archive.rules`: 읽기 전용 보관 규칙
- `.github/workflows/deploy.yml`: GitHub Pages 자동 배포

## 개발 환경과 명령어

Node.js 22를 사용한다.

- `npm ci`: 의존성 설치
- `npm run dev`: 개발 서버 실행, 기본 포트 3000
- `npx tsc --noEmit`: 타입 검사
- `npm run lint`: 코드 검사
- `npm run build`: `build/`에 운영 파일 생성
- `npm run preview`: 빌드 결과 미리보기

`.env`는 Git에서 제외되어 있다.
`.env.example`을 참고하여 로컬 설정을 준비한다.
운영 배포용 환경변수는 GitHub Actions에 별도로 등록되어 있다.

## 구현 원칙

1. 결혼 정보는 먼저 `src/const.ts`를 확인한다.
   새 설정도 가능한 한 이 파일에 모은다.
2. 한국어 주석과 설명을 유지한다.
3. SCSS는 각 컴포넌트의 최상위 클래스 아래에 범위를 제한한다.
4. 간격·글자 크기는 rem과 CSS 변수를 우선 사용한다.
   작은 화면의 root font-size는 `4vw`다.
5. 주요 섹션은 기존 `LazyDiv` 애니메이션 구조를 활용한다.
6. 팝업은 기존 `ModalProvider`와 모달 구성요소를 활용한다.
7. 관리자 데이터나 실제 방명록을 테스트 목적으로 삭제하지 않는다.
8. 수정 범위에 맞는 검사와 데스크톱·모바일 화면 확인을 수행한다.

## 사진

원본은 iCloud Drive의 ‘이재훈 결혼사진’ 폴더에 보관한다.
원본을 덮어쓰지 않고 사이트용 사본을 만든다.

현재 적용:

- 메인: 원본 파일명의 `_25` 사진
- 공유 썸네일: 원본 파일명의 `_15` 사진
- 갤러리: 중복을 제외한 26장

갤러리는 긴 변 최대 1500px, 메인은 최대 1600px로 최적화했다.
이미지 교체 시 `src/images/index.ts`와 `src/const.ts`의 공유 설정을 확인한다.

## 외부 서비스와 보안

Firebase Web Config와 지도·카카오 JavaScript 키는 브라우저에서 사용되는 값이다.
실제 데이터 접근은 Firebase Authentication과 Firestore Security Rules로 통제한다.

다음 정보는 커밋하지 않는다.

- 관리자 비밀번호
- 서비스 계정 JSON
- Firebase Admin SDK 개인 키
- 기타 서버용 비밀키

관리자는 Authentication 계정과 `admins/{UID}`의 `role: "admin"`이 모두 필요하다.
관리자 등록을 위해 방문자의 `admins` 쓰기 권한을 열지 않는다.

## 운영 기능 유지

- 방명록 공개 조회·작성 및 관리자 숨김·삭제
- 참석 의사 제출 및 관리자 조회·CSV 내보내기
- 갤러리, 지도, 전화·문자 연결, 주소·계좌 복사
- 카카오 공유
- 배경 음악 재생·일시정지
- JSON 방명록 보관 모드

운영 사이트의 디자인 시안 URL은 닫혀 있다.
시안은 개발 환경에서만 활성화하며 임의로 공개하지 않는다.

음악 출처는 README에 유지한다.
사용자 요청 없이 청첩장 화면에 출처 문구를 추가하지 않는다.

## 작업 방식

작업 전 `git status`로 기존 변경을 확인한다.
관계없는 변경을 함께 커밋하지 않는다.
사용자가 요청하지 않은 설명 문서 업데이트를 반복하지 않는다.
코드 수정·커밋·배포는 요청 범위 안에서 진행하고 결과를 간단히 설명한다.
