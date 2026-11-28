# 이재훈 ❤️ 홍혜선 모바일 청첩장

2027년 1월 16일 토요일 오후 3시 40분,
카리스호텔 15층 벨라지오 가든홀에서 진행하는 결혼식의 청첩장입니다.

- 청첩장: https://jaihoon33.github.io/wedding-invitation/
- 관리자: https://jaihoon33.github.io/wedding-invitation/admin/
- 저장소: https://github.com/jaihoon33/wedding-invitation

[juhonamnam/wedding-invitation](https://github.com/juhonamnam/wedding-invitation)
템플릿을 바탕으로 제작했습니다.
원본의 Go API·SQLite 의존 부분은 Firebase로 교체했습니다.

## 주요 기능

- 모바일·데스크톱 반응형 청첩장
- 실제 결혼사진 갤러리
- 네이버 지도 및 내비게이션 연결
- 전화·문자 연결, 주소·계좌번호 복사
- 카카오톡 공유
- 실시간 방명록과 게시 전 안내
- 참석 의사 제출
- 관리자 방명록 조회·숨김·삭제
- 관리자 참석 의사 조회·CSV 내보내기
- 공개 방명록 JSON 내보내기
- 배경 음악 재생·일시정지
- 예식 이후 정적 방명록 보관

## 기술 구성

React 19 / Vite 7 / TypeScript / SCSS
Firebase Authentication / Cloud Firestore
GitHub Pages / GitHub Actions

별도의 상시 실행 서버와 Firebase Hosting은 사용하지 않습니다.

## 윈도우 로컬 실행

Git과 Node.js 22를 설치하고 저장소를 내려받습니다.

```powershell
git clone https://github.com/jaihoon33/wedding-invitation.git
cd wedding-invitation
npm ci
if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item -LiteralPath .env.example -Destination .env
}
```

`.env`에 연결 정보를 입력한 뒤 실행합니다.
기존 `.env`가 있다면 덮어쓰지 않습니다.

```powershell
npm run dev
```

`.env`는 Git에서 제외되어 있으므로 clone으로 전달되지 않습니다.
운영 사이트의 GitHub Actions 설정과 로컬 `.env`는 별개입니다.

## 검사와 빌드

```powershell
npx tsc --noEmit
npm run lint
npm run build
npm run preview
```

운영 파일은 `build/`에 생성됩니다.
`main`에 push하면 GitHub Actions가 검사·빌드 후 GitHub Pages에 배포합니다.

## 주요 수정 위치

- `src/const.ts`: 이름, 날짜, 장소, 연락처, 계좌, 음악, 공유 설정
- `src/component/invitation/index.tsx`: 초대 문구
- `src/component/location/index.tsx`: 교통·주차 안내
- `src/images/index.ts`: 사진 목록
- `src/component/cover/`: 메인 사진 표시
- `src/component/gallery/`: 갤러리
- `src/component/shareButton/`: 카카오 공유
- `src/pages/AdminPage.tsx`: 관리자 화면
- `src/env.ts`: 환경변수와 운영 모드

## 현재 사진

원본은 iCloud Drive의 ‘이재훈 결혼사진’ 폴더에 보관합니다.
사이트에는 최적화한 사본만 사용합니다.

- 메인: `KakaoTalk_20261029_184251509_25.jpg`
  → `src/images/wedding/cover.webp`
- 공유 썸네일: `KakaoTalk_20261029_184251509_15.jpg`
  → `public/preview-wedding-20261029.jpg`
- 갤러리: 중복을 제외한 26장, `src/images/wedding/`

갤러리 합계 약 2.16MB, 메인 약 43KB, 공유 썸네일 약 154KB입니다.
원본 파일은 변경하지 않았습니다.

## 카카오 공유

카카오 앱 ID: `1592136`
사용자 정의 템플릿 ID: `138458`

이미지·제목·버튼 및 하단 앱 이름의 출처 링크는
https://jaihoon33.github.io/wedding-invitation/ 으로 연결하도록 설정했습니다.

썸네일 설정은 `src/const.ts`의 `SHARE_IMAGE_FILE`을 사용합니다.
새 사진을 확인할 때는 청첩장에서 새로 공유합니다.

## 운영 문서

- [FIREBASE_SETUP.md](FIREBASE_SETUP.md): Firebase 연결, 관리자 등록, 규칙, 보관 전환
- [MIGRATION_ANALYSIS.md](MIGRATION_ANALYSIS.md): 원본 구조와 현재 변경 사항
- [AGENTS.md](AGENTS.md): 개발 지침

## 주소 유지

청첩장 주소는 QR코드에 사용합니다.
GitHub 계정명과 저장소 이름을 유지해야 기존 주소가 유지됩니다.

## 라이선스

원본 코드의 MIT License와 `LICENSE` 파일을 유지합니다.

## 배경 음악

- 사용곡: 01. Blossom Promenade — 브금통장
- 영상 제목: 예비신부가 만든 프로포즈, 웨딩, 모바일청첩장 무료브금 모음집
- Music by: https://www.youtube.com/@브금통장
- 원본 링크: https://www.youtube.com/watch?v=ugMDZxoE3oc
- 사용 구간: 0:00–2:50, 마지막 2.2초 페이드아웃

제작자가 안내한 개인 모바일 청첩장 사용 조건에 따라
사용곡 번호 댓글과 출처·링크를 기록합니다.
