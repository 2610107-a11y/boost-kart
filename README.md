# 부스트 카트 타임어택 (깃허브 공개판)

브라우저에서 바로 하는 3D 카트 레이싱이에요. 혼자 하는 타임어택, 닉네임과 서킷별 서버 TOP 10, 초대 코드로 들어오는 실시간 대전을 지원해요. 온라인 기능은 Firebase(무료 요금제)로 동작해요.

## 들어 있는 파일

| 파일 | 하는 일 |
|---|---|
| `index.html` | 게임 전체 |
| `firebase-config.js` | Firebase 연결 설정값을 넣는 파일 |
| `database.rules.json` | Firebase Realtime Database 보안 규칙 |
| `THIRD_PARTY_NOTICES.md` | 서킷 데이터와 라이브러리 출처·라이선스 |

`firebase-config.js`가 비어 있어도 게임은 열려요. 그때는 혼자 하는 타임어택(이 기기 기록, 고스트)만 동작해요.

## 1. Firebase 준비 (약 10분)

1. [Firebase 콘솔](https://console.firebase.google.com)에서 새 프로젝트를 만들어요. Google 애널리틱스는 꺼도 돼요.
2. **Authentication**을 시작하고, 로그인 방법에서 **익명(Anonymous)** 을 사용 설정해요. 방문자마다 자동으로 익명 계정이 생기고, 그 계정에 닉네임과 기록이 저장돼요.
3. **Realtime Database**를 만들어요. 위치는 가까운 곳으로 고르고, 잠금 모드로 시작해요.
4. Realtime Database의 **규칙** 탭에 `database.rules.json` 내용을 통째로 붙여 넣고 게시해요.
5. 프로젝트 설정에서 **웹 앱 추가(</>)** 를 눌러 앱을 등록하면 `firebaseConfig` 값이 나와요. 그 값을 `firebase-config.js`의 빈칸에 그대로 옮겨 적어요. `databaseURL`이 빠져 있으면 Realtime Database 화면 위쪽의 주소(`https://….firebaseio.com` 또는 `https://….firebasedatabase.app`)를 넣어 주세요.

설정값(apiKey 등)은 원래 웹페이지에 공개되는 값이라 깃허브에 올려도 괜찮아요. 데이터는 4번의 보안 규칙이 지켜요.

## 2. 깃허브에 올리기

1. 깃허브에서 **공개(Public)** 저장소를 새로 만들어요. 무료 계정은 공개 저장소에서만 GitHub Pages를 쓸 수 있어요.
2. 이 폴더의 파일을 모두 업로드해요. **Add file → Upload files**로 끌어다 놓으면 돼요.
3. 저장소의 **Settings → Pages**에서 배포 브랜치를 `main`, 폴더를 `/ (root)`로 정하고 저장해요.
4. 몇 분 뒤 `https://아이디.github.io/저장소이름/` 주소로 열려요.
5. 로그인 오류가 나면 Firebase **Authentication → 설정 → 승인된 도메인**에 `아이디.github.io`를 추가해 주세요.

## 온라인 기능 동작 방식

- **닉네임:** 누구나 정할 수 있고, 다른 사람이 쓰는 닉네임은 쓸 수 없어요. 브라우저마다 익명 계정이 따로 생기니 브라우저 기록을 지우면 새 계정이 돼요.
- **서버 순위:** 서킷과 바퀴 수(1·3)마다 개인 최고 기록이 저장되고, 서킷 상세 화면에서 TOP 10과 내 순위를 볼 수 있어요.
- **멀티플레이:** 방장이 방을 만들면 6자리 초대 코드가 생겨요. 맵과 바퀴 수는 방장이 정하고, 시작하면 Firebase 서버 시간 기준으로 모두 함께 출발해요. 방은 모두 나가면 자동으로 사라져요.

## 알아둘 점

- Firebase 무료(Spark) 요금제는 Realtime Database **동시 접속이 100명까지**예요. 데이터 전송량에도 월 한도가 있으니, 사람이 많이 몰리면 콘솔의 사용량 화면을 확인해 주세요.
- 기록은 각자의 브라우저가 보내는 값이에요. 보안 규칙이 비정상적인 값(5초 이하·1시간 이상 기록, 남의 기록 덮어쓰기)은 막지만, 작정하고 하는 조작까지 완전히 막지는 못해요.
- 이 게임은 비공식 팬 프로젝트예요. 서킷 데이터 출처는 `THIRD_PARTY_NOTICES.md`에 있어요.
