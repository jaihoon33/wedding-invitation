# Firebase 및 GitHub Pages 설정

이 프로젝트는 GitHub Pages에서 정적 프론트엔드를 제공하고, LIVE 모드에서만
Firebase Authentication과 Cloud Firestore를 사용합니다. Firebase Web Config는
공개 값이며 관리자 비밀번호나 서비스 계정 키는 저장소에 넣지 않습니다.

## 먼저 확인할 공개 정보와 비밀정보

GitHub 저장소가 Public이고 청첩장 사이트도 로그인 없이 열리므로, 사이트 방문자에게
보여주는 정보는 사실상 공개 정보입니다.

| 정보 | 저장 위치 | 공개 여부 |
| --- | --- | --- |
| 예식 일시·장소·이름 | `src/const.ts` | 공개 |
| 전화번호·계좌번호 | `src/const.ts`와 빌드된 JavaScript | **공개** |
| Firebase Web Config | 로컬 `.env`, GitHub Actions Variables, 빌드된 JavaScript | 공개 가능한 식별값 |
| 네이버 지도·카카오 JavaScript 키 | 로컬 `.env`, GitHub Actions Secrets, 빌드된 JavaScript | 브라우저에서 확인 가능하며 허용 도메인 제한 필요 |
| LIVE 방명록·참석 응답 | Cloud Firestore | Security Rules가 접근 통제 |
| ARCHIVE 방명록 | `public/data/guestbook.json` | 공개 |
| 관리자 이메일·비밀번호 | Firebase Authentication | 비밀번호는 GitHub에 저장하지 않음 |
| `serviceAccountKey.json`, Admin SDK 개인 키 | 사용하지 않음 | 절대 GitHub에 올리지 않음 |

현재 전화번호와 계좌번호는 청첩장 방문자가 연락하고 복사할 수 있어야 하므로 공개
사이트 코드에 포함되어 있습니다. 저장소에서만 숨기도록 Actions Secret을 사용해도
브라우저에 전달되는 순간 방문자는 값을 확인할 수 있으므로 보안 수단이 되지 않습니다.
이 정보의 공개가 부담되면 해당 항목을 삭제하거나, 별도의 인증을 통과한 사람에게만
보여주는 기능으로 요구사항을 변경해야 합니다.

로컬 `.env`는 `.gitignore`에 등록되어 GitHub에 올라가지 않습니다. 다만 이 파일에
넣는 Firebase Web Config 자체는 비밀키가 아닙니다. 실제 데이터 보호는
`firestore.rules`와 Firebase Authentication이 담당합니다.

Firebase Web Config의 `apiKey`, `authDomain`, `projectId`, `appId` 등은 브라우저가
Firebase 프로젝트를 찾기 위한 공개 식별값입니다. 이 값만 안다고 관리자 권한을 얻는
구조가 아닙니다. 외부인이 같은 설정값으로 Firestore 요청을 보내더라도 모든 요청은
배포된 Security Rules 검사를 통과해야 합니다.

현재 규칙에서는 공개 청첩장 기능에 필요한 범위만 허용합니다.

- 방문자: 숨김이 아닌 방명록 조회, 형식 검사를 통과한 신규 방명록·참석 응답 작성
- 관리자 로그인 사용자: 방명록 전체 조회, 숨김, 삭제, 참석 응답 조회
- 모든 사용자: 기존 방명록 내용 수정과 `admins` 문서 생성·수정 금지

GitHub에는 `firestore.rules`라는 규칙의 원본이 공개됩니다. 규칙이 공개되어도 우회되는
것은 아니며, 서버의 Firestore가 모든 요청에 그 규칙을 적용합니다. GitHub에 절대
포함하면 안 되는 값은 서비스 계정 JSON, Admin SDK 개인 키, 관리자 비밀번호처럼
Security Rules를 우회하거나 관리자 로그인을 가능하게 하는 자격 증명입니다.

## 1. 재훈이 한 번만 해야 하는 권한 설정

현재 개발자 계정의 기본 `Editor` 역할에는 Firestore 데이터베이스 최초 생성 권한이
없습니다. 재훈이 아래 순서로 개발자 계정에 **Firebase Develop Admin** 역할을 한 번
추가하면, 이후 Firestore 생성·Authentication 설정·Security Rules 배포를 개발자가
직접 진행할 수 있습니다. 재훈은 계속 프로젝트 소유자로 남습니다.

1. 재훈의 Google 계정으로
   [Google Cloud IAM](https://console.cloud.google.com/iam-admin/iam?project=jaihoon-wedding-3964b)을 엽니다.
2. 화면 상단 프로젝트가 `jaihoon-wedding-3964b`인지 확인합니다.
3. 사용자 목록에서 개발자 Google 계정 이메일을 찾습니다.
4. 해당 행 오른쪽의 **주 구성원 수정(Edit principal)** 연필 아이콘을 누릅니다.
5. **다른 역할 추가(Add another role)**를 누릅니다.
6. 역할 검색창에 `Firebase Develop Admin`을 입력합니다.
7. **Firebase Develop Admin**을 선택하고 **저장(Save)**을 누릅니다.
8. 권한 반영에는 몇 분이 걸릴 수 있습니다. 반영 후 개발자에게 완료 사실만
   알려주면 됩니다.

이 역할은 Firebase Authentication, Cloud Firestore, App Check, Security Rules 등에
대한 개발 권한을 포함합니다. 프로젝트 소유자 변경이나 다른 사람의 IAM 권한 부여는
할 수 없습니다. 개발 종료 후에는 같은 화면에서 이 역할을 제거하고 필요한 최소
운영 권한만 다시 부여할 수 있습니다.

## 2. 개발자가 진행하는 Firebase 설정

### 2-1. 계정과 프로젝트 확인

1. [Firebase Console](https://console.firebase.google.com/)에 권한을 받은 개발자 Google 계정으로 로그인합니다.
2. 프로젝트 목록에서 **jaihoon-wedding**을 선택합니다.
3. 화면 상단의 프로젝트 ID가 `jaihoon-wedding-3964b`인지 확인합니다.
4. 우측 상단 프로필 아이콘을 눌러 권한을 받은 개발자 Google 계정인지 확인합니다.

### 2-2. Cloud Firestore 만들기

1. 왼쪽 메뉴에서 **빌드(Build) → Firestore Database**를 누릅니다.
2. 가운데의 **데이터베이스 만들기(Create database)**를 누릅니다.
3. 에디션 선택 화면이 나오면 **Standard edition**을 선택합니다.
4. 데이터베이스 ID는 기본값인 **`(default)`**를 유지합니다.
5. 보안 규칙 선택 화면에서는 **프로덕션 모드에서 시작**을 선택합니다.
6. 위치 선택 화면에서 **Seoul / `asia-northeast3`**를 선택합니다.
   - 서울이 목록에 없다면 임의로 고르지 말고 개발자에게 알려주세요.
   - Firestore 위치는 생성 후 변경할 수 없으므로 이 단계가 중요합니다.
7. **만들기(Create)**를 누르고 데이터 탭이 나타날 때까지 기다립니다.
8. 데이터 탭이 열리면 생성이 완료된 것입니다. 이어서 Security Rules와 인덱스를
   배포합니다.

### 2-3. 이메일/비밀번호 로그인 켜기

1. 왼쪽 메뉴에서 **빌드(Build) → Authentication**을 누릅니다.
2. 처음 들어왔다면 **시작하기(Get started)**를 누릅니다.
3. 상단의 **로그인 방법(Sign-in method)** 탭을 누릅니다.
4. 기본 제공업체에서 **이메일/비밀번호**를 누릅니다.
5. 첫 번째 **이메일 및 비밀번호 로그인 사용 설정**만 켭니다.
6. **이메일 링크(비밀번호가 없는 로그인)**는 끈 상태로 둡니다.
7. **저장**을 누릅니다.

### 2-4. 관리자 로그인 계정 만들기

1. Authentication 상단의 **사용자(Users)** 탭을 누릅니다.
2. **사용자 추가(Add user)**를 누릅니다.
3. 관리자용 이메일과 충분히 긴 비밀번호를 입력합니다.
4. **사용자 추가**를 누릅니다.
5. 생성된 사용자 행의 **사용자 UID**를 복사해 안전한 곳에 적어둡니다.
6. 관리자 비밀번호는 GitHub, 카카오톡, 소스코드, `.env`에 적지 않습니다.
   개발자에게는 비밀번호가 아니라 **UID만** 전달하면 됩니다.

### 2-5. 관리자 UID를 Firestore에 등록하기

1. 왼쪽 메뉴에서 **빌드(Build) → Firestore Database → 데이터**를 엽니다.
2. **컬렉션 시작(Start collection)**을 누릅니다.
3. 컬렉션 ID에 `admins`를 입력하고 **다음**을 누릅니다.
4. 문서 ID의 자동 ID 버튼을 누르지 말고, 앞에서 복사한 **관리자 UID를 그대로 붙여넣습니다.**
5. 첫 필드를 아래처럼 입력합니다.

```text
필드: role
유형: string
값: admin
```

6. **저장**을 누릅니다.

최종 구조는 다음과 같아야 합니다.

```text
admins
  └─ {관리자 UID}
       └─ role: "admin"
```

### 2-6. GitHub Pages 도메인 허용하기

최종 재훈 GitHub 아이디와 Pages 주소가 정해진 뒤 진행합니다.

1. **Authentication → 설정(Settings) → 승인된 도메인(Authorized domains)**을 엽니다.
2. **도메인 추가(Add domain)**를 누릅니다.
3. `재훈GitHub아이디.github.io`만 입력합니다.
   - `https://`와 `/wedding-invitation/` 경로는 입력하지 않습니다.
4. 추가 결과가 목록에 표시되는지 확인합니다.

## 3. 웹 앱 등록 상태

`jaihoon-wedding-3964b`의 웹 앱 등록과 로컬 Firebase Web Config 연결은 완료했습니다.
Firebase Hosting은 사용하지 않으며 GitHub Pages로 배포합니다.

## 4. 관리자 권한 동작 방식

Authentication에서 만든 관리자 사용자의 UID를 복사한 뒤 Firestore Console에서
아래 문서를 만듭니다. 문서 안에는 구분용 필드 하나만 있어도 됩니다.

```text
admins/{관리자 UID}
  role: "admin"
```

클라이언트는 비밀번호를 저장하지 않습니다. Firestore Rules는 로그인 UID에 해당하는
`admins/{uid}` 문서가 존재할 때만 숨김, 삭제, 관리자 조회를 허용합니다.

Authentication의 Authorized domains에는 최종 GitHub Pages 호스트
`재훈GitHub아이디.github.io`를 추가합니다.

## 5. 로컬 환경변수

`.env.example`을 `.env`로 복사하고 Firebase Console의 웹 앱 설정값을 입력합니다.

```bash
cp .env.example .env
```

LIVE 운영 시 `VITE_GUESTBOOK_MODE=live`, 결혼식 이후 정적 보관 시
`VITE_GUESTBOOK_MODE=archive`를 사용합니다. 참석 의사 기능까지 사용하므로
`VITE_STATIC_ONLY=false`를 유지합니다.

## 6. Security Rules와 인덱스 배포

로컬에서 Firebase CLI 로그인과 프로젝트 연결을 마친 뒤 LIVE 규칙을 배포합니다.

```bash
npx firebase-tools login
npx firebase-tools deploy --only firestore:rules,firestore:indexes
```

`firestore.rules`는 공개 조회, 형식이 검증된 신규 방명록 작성, 형식이 검증된 참석
응답 작성을 허용합니다. 수정·삭제·숨김과 참석 응답 조회는 관리자만 가능합니다.

## 7. GitHub Pages 변수

최종 저장소의 **Settings → Secrets and variables → Actions → Variables**에 아래 값을
등록합니다.

```text
VITE_FIREBASE_API_KEY
VITE_FIREBASE_AUTH_DOMAIN
VITE_FIREBASE_PROJECT_ID
VITE_FIREBASE_STORAGE_BUCKET
VITE_FIREBASE_MESSAGING_SENDER_ID
VITE_FIREBASE_APP_ID
VITE_GUESTBOOK_MODE=live
VITE_STATIC_ONLY=false
```

네이버 지도와 카카오 JavaScript 키는 빌드 로그 노출을 줄이기 위해 Actions Secrets에
등록합니다. 다만 사이트 실행에 필요한 클라이언트 키라서 배포된 JavaScript에서는
확인할 수 있습니다. 네이버·카카오 개발자 콘솔에서 최종
`https://재훈GitHub아이디.github.io` 도메인만 사용하도록 제한합니다. GitHub Pages는
Settings → Pages에서 GitHub Actions를 배포 소스로 선택합니다. 저장소 이름을
`wedding-invitation`으로 유지하면 코드의 base path도 그대로 사용할 수 있습니다.

관리자 페이지 주소는 다음과 같습니다.

```text
https://재훈GitHub아이디.github.io/wedding-invitation/admin/
```

## 8. 결혼식 이후 ARCHIVE 전환

1. 관리자 페이지에서 `guestbook.json 내려받기`를 누릅니다.
2. 받은 파일로 `public/data/guestbook.json`을 교체합니다.
3. GitHub Actions 변수 `VITE_GUESTBOOK_MODE`를 `archive`로 변경합니다.
4. Firestore 쓰기를 모두 닫는 규칙을 배포합니다.

```bash
npx firebase-tools deploy --only firestore:rules --config firebase.archive.json
```

5. 변경을 GitHub Pages에 배포하고 방명록 조회를 확인합니다.

이후 정적 JSON 조회가 확인되면 Firebase 프로젝트를 제거해도 청첩장과 방명록 기록은
GitHub Pages에서 계속 표시됩니다.

## 운영 시 확인할 점

- 공개 작성 기능은 정형화된 스팸을 완전히 막지는 못합니다. 사용량이 예상보다 늘면
  Firebase App Check를 추가하고 Firestore 요청 지표를 확인합니다.
- 지도 좌표는 주소 기반으로 설정했습니다. 실제 건물 핀 위치와 네이버·카카오 장소
  검색 결과를 배포 전에 휴대폰에서 확인합니다.
- 최종 GitHub 계정이 정해지면 QR은 최종 Pages URL로 생성합니다. 같은 계정과 저장소
  이름을 유지하면 이후 콘텐츠 변경에도 QR을 다시 만들 필요가 없습니다.
