# Firebase 및 GitHub Pages 운영 설정

## 현재 프로젝트

- Firebase 프로젝트 ID: `jaihoon-wedding-3964b`
- Firestore 데이터베이스: `(default)`
- Firestore 위치: `asia-northeast3`
- 요금제: Spark
- 웹 호스팅: GitHub Pages
- Firebase Hosting 및 Admin SDK: 사용하지 않음

Firebase Console:
https://console.firebase.google.com/project/jaihoon-wedding-3964b/overview

기존 프로젝트와 데이터베이스가 이미 만들어져 있습니다.
윈도우로 개발 환경을 옮긴다고 새 프로젝트를 만들 필요는 없습니다.

## 서비스 구성

GitHub Pages의 프론트엔드가 Firebase Web SDK로
Authentication과 Firestore에 연결합니다.

- `guestbook`: 방명록
- `attendance`: 참석 의사
- `admins`: 관리자 권한 확인

GitHub 저장소와 Firebase 프로젝트의 소유자가 달라도 연결할 수 있습니다.
개발자는 각 서비스에서 부여받은 권한으로 작업합니다.

## 로컬 환경변수

기존 `.env`가 없다면 PowerShell에서 복사합니다.

```powershell
if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item -LiteralPath .env.example -Destination .env
}
```

필요한 항목:

```dotenv
VITE_NAVER_MAP_CLIENT_ID=
VITE_KAKAO_SDK_JS_KEY=
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=jaihoon-wedding-3964b
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_GUESTBOOK_MODE=live
VITE_STATIC_ONLY=false
```

Firebase 값은 프로젝트 설정 → 일반 → 등록된 웹 앱의
SDK 설정에서 확인합니다.

지도·카카오 값은 해당 서비스의 기존 앱 설정에서 확인합니다.
개발 PC가 바뀌었다고 기존 키를 재발급하지 않습니다.

`.env`는 Git에서 제외됩니다.
연결값을 수정했다면 개발 서버를 다시 실행합니다.

## GitHub Actions 설정

저장소의 Settings → Secrets and variables → Actions에 등록합니다.

Secrets:

- `VITE_NAVER_MAP_CLIENT_ID`
- `VITE_KAKAO_SDK_JS_KEY`

Variables:

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`
- `VITE_GUESTBOOK_MODE=live`
- `VITE_STATIC_ONLY=false`

현재 운영 배포에는 이미 설정되어 있습니다.
로컬 `.env`가 없어도 운영 배포는 별도 설정값을 사용합니다.

Settings → Pages의 배포 소스는 GitHub Actions입니다.
`main`에 push하면 `.github/workflows/deploy.yml`이 배포합니다.

## 공개 설정과 비밀정보

Firebase Web Config는 브라우저에서 사용되는 공개 가능한 식별값입니다.
지도·카카오 JavaScript 키도 배포된 브라우저 코드에서 확인 가능합니다.

데이터 권한은 Firestore Security Rules와 Authentication으로 통제합니다.
지도·카카오에는 운영 도메인 제한을 유지합니다.

저장소에 넣지 않는 정보:

- 관리자 비밀번호
- 서비스 계정 JSON
- Firebase Admin SDK 개인 키
- 서버용 비밀키

관리자 비밀번호를 `.env`에 넣지 않습니다.

## 관리자 추가

Authentication 계정 생성과 Firestore 관리자 등록이 모두 필요합니다.

1. Firebase Console에서 프로젝트 ID를 확인합니다.
2. Authentication → 사용자 → 사용자 추가를 엽니다.
3. 로그인에 사용할 이메일과 새 비밀번호를 직접 입력합니다.
4. 사용자 추가 후 해당 계정의 UID를 복사합니다.
5. Firestore Database → 데이터 → `admins` 컬렉션을 엽니다.
6. 문서 추가를 누릅니다.
7. 문서 ID에 복사한 UID를 그대로 넣습니다.
   자동 ID를 사용하지 않습니다.
8. 필드를 다음과 같이 입력하고 저장합니다.

```text
필드: role
유형: string
값: admin
```

구조:

```text
admins/{Authentication UID}
  role: "admin"
```

로그인 주소:
https://jaihoon33.github.io/wedding-invitation/admin/

여기서 만든 이메일·비밀번호는 청첩장 관리자 로그인에 사용합니다.
Google 계정 로그인 비밀번호와 별개로 관리합니다.

`admins` 문서는 Firebase Console의 권한 있는 운영자가 등록합니다.
일반 웹사이트 사용자에게 `admins` 생성·수정 권한을 열지 않습니다.

## 현재 관리자 등록 상태

2026-10-28 기준:

- 개발자 계정과 신랑 계정이 Authentication에 등록되어 있습니다.
- 신랑 계정의 `admins/{UID}`에 `role: "admin"`을 저장한 것까지 확인했습니다.
- 비밀번호는 사용자가 직접 입력했습니다.

## 현재 보안 규칙

규칙 원본: `firestore.rules`

방명록:

- 방문자는 `hidden=false`인 글 조회 가능
- 이름 `1~20`자, 메시지 `1~200`자 검증
- 신규 글은 `hidden=false`, 서버 작성 시각 사용
- 방문자의 기존 글 수정·삭제 금지
- 관리자는 숨김 상태 변경과 삭제 가능
- 관리자의 방명록 본문·이름·작성 시각 변경도 금지

참석 의사:

- 방문자는 형식에 맞는 신규 응답 제출 가능
- 일반 방문자의 응답 조회 금지
- 관리자만 응답 조회 가능
- 규칙상 수정·삭제도 관리자만 가능
- 현재 관리자 화면은 조회와 CSV 내보내기를 제공

관리자 목록:

- 로그인 사용자는 자기 UID의 관리자 문서만 조회 가능
- 클라이언트의 관리자 목록 조회·생성·수정·삭제 금지

나머지 경로는 기본 차단합니다.

## 규칙 및 인덱스 배포

코드의 `firestore.rules`를 수정하거나 GitHub에 push하는 것만으로
운영 Firestore 규칙이 바뀌지는 않습니다.

규칙을 변경할 때만 권한 있는 Google 계정으로 로그인하여 배포합니다.

```powershell
npx firebase-tools login
npx firebase-tools deploy --project jaihoon-wedding-3964b --only "firestore:rules,firestore:indexes"
```

기존 `.firebaserc`도 같은 프로젝트를 가리킵니다.
배포 전에 프로젝트 ID와 적용할 규칙 파일을 확인합니다.

공개 방명록 조회용 복합 인덱스는 `firestore.indexes.json`에 있습니다.

## 도메인

운영 Pages 호스트:
`jaihoon33.github.io`

청첩장 경로:
`/wedding-invitation/`

Firebase Authentication의 승인된 도메인에는 경로가 아닌 호스트를 사용합니다.
네이버·카카오 설정에서도 SDK 허용 도메인과 공유 링크 설정을 구분합니다.

카카오 공유의 하단 출처 링크는 기본 도메인만으로 경로를 지정할 수 없어
사용자 정의 템플릿 `138458`에서 전체 경로를 설정했습니다.

## 예식 이후 읽기 전용 보관

파일:

- `public/data/guestbook.json`
- `firestore.archive.rules`
- `firebase.archive.json`

권장 전환 순서:

1. 공개 글을 확정하고 Firestore 쓰기를 봉인합니다.

   ```powershell
   npx firebase-tools deploy --project jaihoon-wedding-3964b --only firestore:rules --config firebase.archive.json
   ```

2. 관리자 화면에서 `guestbook.json`을 내려받습니다.
   봉인 규칙에서도 관리자 조회는 허용됩니다.
3. 받은 파일로 `public/data/guestbook.json`을 교체합니다.
4. 참석 의사 CSV도 필요한 경우 별도로 내려받아 보관합니다.
   참석 의사 CSV는 공개 저장소에 올리지 않습니다.
5. GitHub Actions Variables를 변경합니다.

   ```dotenv
   VITE_GUESTBOOK_MODE=archive
   VITE_STATIC_ONLY=true
   ```

6. JSON 파일을 커밋·push하여 청첩장을 다시 배포합니다.
7. 새 글 작성과 참석 제출이 닫히고 JSON 방명록이 보이는지 확인합니다.

주의:

- 현재 JSON 내보내기는 공개 글(`hidden=false`)만 저장합니다.
- 숨김 글은 공개 JSON에 포함하지 않습니다.
- 이 JSON은 Firestore 전체의 비공개 백업과는 다릅니다.
- 환경변수 변경만으로 Firestore 쓰기가 봉인되지는 않습니다.
- JSON 방식이 확인되면 공개 청첩장과 방명록은 Firebase 없이도 표시할 수 있습니다.

Firebase 프로젝트 삭제는 위 전환 과정과 별개의 결정입니다.
