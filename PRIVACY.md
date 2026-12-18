# Market Pulse 개인정보 처리방침

시행일: 2026-12-18

이 글은 App Store · TestFlight로 받는 Market Pulse(맥 · 아이폰 · 아이패드)에 적용됩니다. Market Pulse는 관심종목의 주가 · 외국계 거래원 · 뉴스를 보는 조회 전용 앱입니다. 주문 · 매매 · 잔고 기능은 없고, 증권 계좌 정보를 받지 않습니다.

## 다루는 데이터

| 데이터 | 쓰는 곳 | 저장 위치 · 기간 |
|---|---|---|
| Google 계정 이메일 주소 | 로그인, 관리자 승인, 사용자별 관심종목 구분 | 개발자 서버(AWS 서울 리전). 승인 기록은 지울 때까지 |
| 관심종목 · 카드 배치 | 내 목록 보여 주기 | 개발자 서버. 지우거나 바꿀 때까지 |
| AI 분석 사용 횟수 | 하루 10회 제한 | 개발자 서버. 3일 뒤 자동 삭제 |
| AI 분석 요청 기록(요청한 이메일 · 종목 · 시각) | 작업 관리, 문제 찾기 | 개발자 서버. 끝난 작업 기록은 90일 뒤 자동 삭제, 종목의 마지막 작업은 그 종목을 다음에 분석할 때까지 |
| 서버 기록(로그인 · 요청 · 오류, 이메일 주소가 들어갈 수 있음) | 문제 찾기, 보안 | 개발자 서버. 30일 뒤 자동 삭제 |
| 로그인 토큰 | 다시 로그인하지 않고 쓰기 | 이 기기의 키체인 |
| 앱 설정(화면 모드 · 테마 등) | 고른 대로 보이기 | 이 기기의 앱 설정 |
| 앱 로그 | 문제 찾기 | 이 기기의 앱 데이터 폴더 |

- 로그인은 Google 계정으로 합니다. 앱은 Google 비밀번호를 보거나 저장하지 않으며, 개발자 서버는 Google에서 이메일 주소만 받습니다. Google 로그인에는 [Google 개인정보처리방침](https://policies.google.com/privacy)이 적용됩니다.
- AI 분석은 사용자가 누를 때만 서버에서 시작합니다. AI 모델(AWS Bedrock)에는 종목의 공개 시세 · 거래원 · 뉴스만 보내고 이메일 등 개인정보는 보내지 않습니다. 분석 결과는 종목별로 저장되어 그 종목을 보는 사용자에게 함께 보입니다.
- 분석 도구 · 광고 · 추적이 없습니다. 데이터를 팔거나 남에게 주지 않습니다.
- 앱 로그는 사용자가 「로그 내보내기…」로 직접 저장할 때만, 사용자가 고른 곳으로 나갑니다.

## 지우는 법

- 관심종목은 앱의 편집 화면에서 지웁니다.
- 이 기기의 로그인 토큰은 설정 › 「로그아웃」, 앱 설정은 「저장된 값 초기화」, 로그는 설정 › 로그에서 지웁니다. 앱을 지우면 이 기기의 데이터도 함께 지워집니다.
- 계정(승인 기록 · 관심종목 · 카드 배치 · 분석 요청 기록)을 서버에서 모두 지우려면 아래 문의처로 요청해 주세요. 받은 뒤 지체 없이 지우고 답합니다.

## 문의

https://github.com/d2ntr5/market-pulse-releases/issues

---

# Market Pulse Privacy Policy

Effective: 2026-12-18

This policy applies to Market Pulse for Mac, iPhone and iPad as distributed through the App Store and TestFlight. Market Pulse is a view-only app for watching prices, foreign broker flows and news for the stocks you follow. It has no ordering, trading or balance features and never asks for brokerage account details.

## Data Market Pulse handles

| Data | Used for | Where it is stored and for how long |
|---|---|---|
| Your Google account email address | Sign-in, administrator approval, keeping each user's watchlist separate | The developer's server (AWS, Seoul region); the approval record is kept until deleted |
| Watchlist and card layout | Showing your list | The developer's server, until you remove or change them |
| AI analysis count | The limit of 10 analyses a day | The developer's server; deleted automatically after 3 days |
| AI analysis requests (requesting email, stock, time) | Managing jobs and finding problems | The developer's server; finished-job records are deleted automatically after 90 days, and a stock's latest job is kept until that stock is analyzed again |
| Server logs (sign-ins, requests, errors; may include your email address) | Finding problems and security | The developer's server; deleted automatically after 30 days |
| Sign-in token | Staying signed in | The keychain on this device |
| App settings (appearance, theme, etc.) | Working the way you chose | The app's settings on this device |
| App logs | Finding problems | The app's data folder on this device |

- You sign in with your Google account. The app never sees or stores your Google password, and the developer's server receives only your email address from Google. [Google's Privacy Policy](https://policies.google.com/privacy) applies to Google sign-in.
- AI analysis runs on the server only when you ask for it. Only the stock's public prices, broker flows and news are sent to the AI model (AWS Bedrock), never your email address or other personal data. Results are stored per stock and shown to every user who views that stock.
- There are no analytics, advertising or tracking tools. No data is sold or shared.
- App logs leave the app only when you export them yourself with “로그 내보내기…”, to a place you choose.

## Deleting your data

- Remove stocks in the app's edit screen.
- Remove the sign-in token on this device with Settings › “로그아웃”, app settings with “저장된 값 초기화”, and logs in Settings › 로그. Deleting the app also deletes its data on this device.
- To delete your account (approval record, watchlist, card layout and analysis requests) from the server entirely, send a request to the contact below. It will be deleted promptly and you will receive a reply.

## Contact

https://github.com/d2ntr5/market-pulse-releases/issues
