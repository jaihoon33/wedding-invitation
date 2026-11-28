# 이재훈 ❤️ 홍혜선 모바일 청첩장

2027년 1월 16일 토요일 오후 3시 40분, 카리스호텔 15층 벨라지오 가든홀에서
진행하는 결혼식의 모바일 청첩장입니다.

이 프로젝트는 [juhonamnam/wedding-invitation](https://github.com/juhonamnam/wedding-invitation)
오픈소스 템플릿을 바탕으로 만들었습니다. 기존 디자인과 지도·갤러리·계좌 복사·카카오
공유 기능을 유지하면서 Go API와 SQLite 방명록을 Firebase로 교체했습니다.

## 주요 기능

- 모바일·데스크톱 반응형 청첩장
- 사진 갤러리, 네이버 지도와 내비게이션 연결
- 연락처, 계좌번호 복사, 카카오톡 공유
- Cloud Firestore 실시간 방명록
- Firestore 참석 의사 저장
- Firebase Authentication 관리자 로그인과 방명록 숨김·삭제
- 결혼식 이후 정적 JSON 방명록 보관 모드
- GitHub Pages 자동 배포

## 로컬 실행

Node.js 22를 설치한 뒤 아래 명령을 실행합니다.

```bash
npm install
cp .env.example .env
npm run dev
```

Firebase 프로젝트 생성, 관리자 등록, Security Rules 배포, GitHub Actions 변수 등록은
[FIREBASE_SETUP.md](./FIREBASE_SETUP.md)를 참고하세요. 원본과 변경 구조의 파일별 분석은
[MIGRATION_ANALYSIS.md](./MIGRATION_ANALYSIS.md)에 정리되어 있습니다.

## 주요 설정 파일

- `src/const.ts`: 신랑·신부, 혼주, 일시, 장소, 연락처, 계좌, 지도 좌표
- `src/component/invitation/index.tsx`: 초대 문구
- `src/component/location/index.tsx`: 교통·자가용 안내
- `src/env.ts`: Firebase, 지도, 카카오 SDK, LIVE/ARCHIVE 모드
- `public/data/guestbook.json`: Firebase 제거 이후 읽을 정적 방명록
- `firestore.rules`: LIVE 운영 보안 규칙
- `firestore.archive.rules`: 결혼식 이후 읽기 전용 보안 규칙

## 명령어

```bash
npm run dev
npm run lint
npm run build
npm run preview
```

프로덕션 빌드는 `build/`에 생성됩니다. GitHub Actions가 `main` 브랜치 변경 사항을
GitHub Pages로 배포합니다. 저장소 이름은 `wedding-invitation`으로 유지해야 현재 base
path와 관리자 주소 `/wedding-invitation/admin/`가 그대로 동작합니다.

## 라이선스

원본 프로젝트와 동일하게 MIT License를 따릅니다.

### 배경 음악

- 사용곡: **01. Blossom Promenade** — 브금통장
- Title : 예비신부가 만든 프로포즈, 웨딩, 모바일청첩장 무료브금 모음집
- Music by [@브금통장](https://www.youtube.com/@브금통장)
- link : https://www.youtube.com/watch?v=ugMDZxoE3oc
- 제작자는 사용곡 번호 댓글과 출처·링크 표기를 조건으로 개인 모바일 청첩장 사용을 허용합니다.
- 원본의 0:00–2:50 구간을 사용하고 마지막 2.2초에 페이드아웃을 적용했습니다.
