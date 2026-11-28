# 원본 구조와 현재 변경 사항

## 원본

프론트엔드:
https://github.com/juhonamnam/wedding-invitation

서버:
https://github.com/juhonamnam/wedding-invitation-server

원본의 동적 기능은 프론트엔드에서 Go API 서버를 호출하고
서버가 SQLite에 방명록·참석 정보를 저장하는 구조였습니다.

현재는 Go 서버를 사용하지 않고 Firebase로 대체했습니다.

## 1. 기존 서버 API 의존 파일

### src/component/guestbook/index.tsx

원본:

- `VITE_SERVER_URL/guestbook` 호출
- 방명록 조회·작성·글별 비밀번호 기반 삭제
- 서버가 없을 때 `offlineGuestBook.json` 사용

현재:

- 화면은 기존 컴포넌트에서 구성
- 데이터 처리는 `src/services/guestbookService.ts`로 분리
- LIVE는 Firestore, ARCHIVE는 정적 JSON 사용
- 일반 방문자의 글 수정·삭제 기능 없음
- 작성 전 게시 확인 안내 제공

### src/component/information/attendance.tsx

원본:

- `VITE_SERVER_URL/attendance` 호출

현재:

- `src/services/attendanceService.ts`를 통해 Firestore에 저장
- 신랑·신부측, 이름, 식사 여부, 인원, 서버 작성 시각 저장

### src/env.ts

원본:

- Go 서버 주소 및 정적 모드 설정

현재:

- Firebase Web Config
- 네이버·카카오 JavaScript 설정
- LIVE/ARCHIVE 및 참석 기능 활성화 설정

### .github/workflows/deploy.yml, .env.example

Go 서버 주소 전달을 제거하고
Firebase Web Config와 운영 모드를 전달하도록 변경했습니다.

## 2. 방명록 관련 파일

- `src/component/guestbook/index.tsx`: 목록·작성·전체보기 UI
- `src/component/guestbook/index.scss`: 스타일
- `src/services/guestbookService.ts`: 데이터 처리
- `public/data/guestbook.json`: 예식 이후 공개 보관 데이터

현재 동작:

- 메인에서 최신 공개 글 3개 실시간 조회
- 전체보기는 페이지당 5개
- 관리자 목록은 페이지당 20개
- 전체 데이터를 500개로 잘라내지 않음
- JSON 내보내기는 배치 조회로 공개 글 전체를 수집

데이터:

```text
guestbook/{documentId}
  name
  message
  createdAt
  hidden
```

Firestore 규칙에서도 이름·메시지 길이와 필드 형식을 검증합니다.

## 3. 참석 의사 관련 파일

- `src/component/information/attendance.tsx`: 안내 및 입력 UI
- `src/services/attendanceService.ts`: 제출·관리자 조회·CSV 내보내기
- `src/pages/AdminPage.tsx`: 관리자 참석 의사 탭

데이터:

```text
attendance/{documentId}
  side
  name
  meal
  count
  createdAt
```

일반 방문자는 제출만 가능하며 목록을 조회할 수 없습니다.
관리자 화면은 페이지당 20개 조회와 전체 CSV 내보내기를 제공합니다.

## 4. Firebase 및 관리자 관련 추가 파일

- `src/firebase/firebase.ts`
- `src/services/guestbookService.ts`
- `src/services/attendanceService.ts`
- `src/pages/AdminPage.tsx`
- `src/pages/admin.scss`
- `firestore.rules`
- `firestore.archive.rules`
- `firestore.indexes.json`
- `firebase.json`
- `firebase.archive.json`
- `.firebaserc`

관리자 권한은 Authentication UID와
`admins/{UID}`의 `role: "admin"`을 함께 확인합니다.

관리자 비밀번호를 JavaScript에 하드코딩하지 않습니다.

`vite.config.ts`는 `build/admin/index.html`도 생성하여
GitHub Pages에서 관리자 주소 직접 접근을 지원합니다.

## 5. 유지·개선한 UI

다음 구성은 원본을 바탕으로 유지하거나 개선했습니다.

- 메인·예식 정보·초대 문구
- 달력·디데이
- 사진 캐러셀과 전체보기
- 네이버 지도와 내비게이션
- 연락처·계좌번호·주소 복사
- 카카오톡 공유
- 참석 의사 양식
- 모달·스크롤 애니메이션·SDK 상태 관리

추가·변경:

- 연핑크 배경과 흰 꽃잎 효과
- 축하 화환 외부 구매 링크
- 식사 안내 섹션 삭제
- 주차 안내 추가
- 배경 음악 재생·일시정지
- 공개 시안 URL 비활성화
- 화면 좌우 정렬 보정

디자인 시안 소스는 남아 있으며 개발 환경에서만 접근합니다.

## 6. 카카오 공유 수정

초기 문제:

- 과거 개발자 도메인을 공유할 가능성
- 하단 앱 이름이 재훈이 Pages 호스트 루트로 연결됨

현재:

- `INVITATION_URL`을 공식 청첩장 주소로 고정
- HTML의 `og:url`과 `og:image` 수정
- 사용자 정의 템플릿 `138458` 사용
- 이미지·제목·버튼·하단 출처 링크를 청첩장으로 연결
- `TITLE`, `DESCRIPTION`, `IMAGE`를 템플릿 인자로 전달

관련:

- `src/const.ts`
- `src/component/shareButton/index.tsx`
- `index.html`
- `vite.config.ts`
- 카카오디벨로퍼스의 앱 및 템플릿 설정

## 7. 실제 결혼사진 적용

2026-10-29, 커밋 `1e70509`에 반영했습니다.

원본:

- iCloud Drive ‘이재훈 결혼사진’
- JPEG 28장, 합계 약 327MB
- 원본 변경 없음

중복:

- `_26`은 `_16`과 동일
- `_27`은 `_20`과 동일

적용:

- 갤러리 26장: `src/images/wedding/photo-00.webp` ~ `photo-25.webp`
- 메인 `_25`: `src/images/wedding/cover.webp`
- 공유 `_15`: `public/preview-wedding-20261029.jpg`

최적화:

- 갤러리 긴 변 최대 1500px
- 메인 긴 변 최대 1600px
- 갤러리 합계 약 2.16MB
- 메인 약 43KB
- 공유 사진 약 154KB
- 전체 사진 선다운로드 제거
- 이전·다음 사진만 미리 준비
- 전체보기 사진 지연 로딩
- 인디케이터 줄바꿈
- 메인 전신이 잘리지 않도록 `contain` 적용

타입 검사·Lint·빌드·GitHub Pages 배포 성공을 확인했습니다.
데스크톱의 새 메인 사진 표시도 확인했습니다.

2026-10-30 윈도우에서 추가 확인:

- Node.js 22에서 의존성 설치, 타입 검사·Lint·빌드 통과
- 400px 모바일 미리보기에서 메인 전신 표시와 가로 넘침 없음 확인
- 갤러리 사진 전환과 인디케이터 26개의 두 줄 배치 확인
- 전체보기 26장과 지연 로딩 설정, 마지막 사진 선택 확인
- 마지막 사진에서 첫 사진으로 순환 이동 확인

남은 확인:

- 실제 카카오톡에서 새로 공유한 썸네일·링크

## 8. 윈도우 인계

기능 코드와 최적화 사진은 `main`에 커밋되어 있습니다.
원본 사진을 다시 올리거나 다시 압축할 필요는 없습니다.

로컬 `.env`는 Git에서 제외되어 별도 준비가 필요합니다.
운영 배포용 변수는 GitHub Actions에 등록되어 있습니다.

`src/icons/petal 2.png`는 현재 코드에서 사용하지 않습니다.
실제 꽃잎 효과는 커밋된 `src/icons/petal.png`를 사용합니다.

이 문서의 인계 기준 최신 기능 커밋:
`1e70509 Apply optimized wedding photos and official share thumbnail`
