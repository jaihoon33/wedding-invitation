# 원본 구조 분석 및 Firebase 전환 내역

## 1. 기존 서버 API 의존 파일

- `src/component/guestbook/index.tsx`
  - `VITE_SERVER_URL/guestbook`을 호출해 목록 조회, 작성, 비밀번호 기반 삭제를 수행했습니다.
  - 서버가 없으면 `offlineGuestBook.json`을 읽었습니다.
- `src/component/information/attendance.tsx`
  - `VITE_SERVER_URL/attendance`로 참석 정보를 전송했습니다.
- `src/env.ts`
  - `VITE_SERVER_URL`, `VITE_STATIC_ONLY`를 노출했습니다.
- `.github/workflows/deploy.yml`, `.env.example`
  - Go API 서버 주소를 빌드 환경에 전달했습니다.

## 2. 방명록 관련 파일

- `src/component/guestbook/index.tsx`: 목록, 작성, 전체 보기, 삭제 UI와 API 호출이 한 파일에 결합돼 있었습니다.
- `src/component/guestbook/index.scss`: 방명록 카드와 모달 스타일입니다.
- `src/component/guestbook/offlineGuestBook.json`: 원본 예식의 과거 방명록 데이터였습니다.

전환 후 UI는 `src/component/guestbook/index.tsx`, 데이터 처리는
`src/services/guestbookService.ts`가 담당합니다. LIVE 모드는 Firestore 실시간 구독을,
ARCHIVE 모드는 `public/data/guestbook.json` 조회를 사용합니다.

## 3. 참석 여부 관련 파일

- `src/component/information/attendance.tsx`: 참석 안내 및 입력 폼, Go API 호출이 들어 있었습니다.
- `src/component/information/index.tsx`: `VITE_STATIC_ONLY` 값에 따라 참석 기능을 표시했습니다.

전환 후 폼 UI는 유지하고 저장만 `src/services/attendanceService.ts`의 Firestore 쓰기로
교체했습니다.

## 4. Firebase 전환을 위해 변경·추가한 파일

- `src/firebase/firebase.ts`: Firebase App, Auth, Firestore 초기화
- `src/services/guestbookService.ts`: LIVE/ARCHIVE 조회, 작성, 관리자 숨김·삭제, JSON 내보내기
- `src/services/attendanceService.ts`: 참석 응답 저장
- `src/pages/AdminPage.tsx`, `src/pages/admin.scss`: Firebase Auth 관리자 페이지
- `firestore.rules`: LIVE 보안 규칙
- `firestore.archive.rules`: 결혼식 이후 쓰기를 모두 막는 규칙
- `firestore.indexes.json`: 공개 방명록 조회 복합 인덱스
- `firebase.json`, `firebase.archive.json`: 규칙 배포 설정
- `.env.example`, `.github/workflows/deploy.yml`: Firebase Web Config와 모드 설정
- `vite.config.ts`: GitHub Pages에서 `/admin/` 직접 접근이 가능하도록 정적 진입 파일 생성

## 5. 그대로 유지한 파일과 기능

- `src/component/cover`: 표지와 예식 정보
- `src/component/calendar`: 달력과 디데이
- `src/component/gallery`, `src/images`: 사진 갤러리
- `src/component/location`의 지도 UI와 내비게이션 연동 구조
- `src/component/information/index.tsx`의 계좌번호 복사 UI
- `src/component/shareButton`: 카카오톡 공유
- `src/component/modal`, `src/component/lazyDiv`, `src/component/bgEffect`, `src/component/store`: 모달, 애니메이션, SDK 상태 관리
- 전체 SCSS 기반 반응형 카드 디자인

결혼 정보, 초대 문구, 교통 안내는 제공받은 내용으로 바꿨고 사진 및 SNS 미리보기
이미지는 기존 파일을 유지했습니다.
