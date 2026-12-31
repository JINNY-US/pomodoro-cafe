# 지니 뽀모도로 — cafe pomodoro

▶ **라이브**: https://jinny-us.github.io/pomodoro-cafe/

뽀모도로 타이머입니다.
카페로 입장해 음료와 사이즈를 고르고, 닉네임과 오늘의 목표를 적은 뒤 집중합니다.
빌드 도구 없이 `index.html` + 정적 자산만으로 동작하는 단일 페이지 웹앱입니다.

## 주요 기능

- **PC 풀스크린 화면** — 데스크톱(760px 이상)에서는 입구·메뉴·사이즈·영수증·포스트잇·집중 화면이 브라우저 창 전체(100vw×100vh)를 채우는 풀스크린 레이아웃으로 확장 (모바일 레이아웃은 그대로)
  - 메뉴는 큼직한 3×2 메뉴판 보드, 사이즈는 좌우 2컬럼(왼쪽 큰 미리보기 / 오른쪽 사이즈 목록 + 다음 버튼)
  - 집중 화면은 테두리 박스 없이 창 전체로 펼쳐지고, 배경 5종이 화면 끝까지 이어지며 나무 테이블이 가로 전체 너비로 깔림
  - 하단 ASMR 믹서·볼륨 바는 화면 아래 한 줄 도크로 중앙 정렬
- **외관 입장** — `cafe pomodoro` 카페 외관(`assets/cafe-exterior.webp`)을 눌러 입장
- **입간판 링크** — 외관 오른쪽 `Jinny_us / est. 2026` A자 입간판(`assets/signboard-jinny.webp`, 누끼 레이어)을 누르면 [just-one-10minutes](https://jinny-us.github.io/just-one-10minutes/index.html) 게임 사이트가 새 탭으로 열림 (추후 포트폴리오로 교체 예정)
- **음료 6종** — 아이스 아메리카노 · 카페라떼 · 말차라떼 · 딸기스무디 · 핫초코 · 허브티
- **사이즈 4종 (집중 시간)** — 스몰 30분 · 미디움 45분 · 라지 60분 · 언리미티드(무제한)
  - 사이즈를 고르면 미리보기 음료가 즉시 커지거나 작아집니다
- **영수증 닉네임** — 감열지 영수증에 새겨지는 닉네임 (기본값 `손님` — 비워 두면 회색 힌트로 보이고, 적지 않고 넘어가면 `손님`으로 진행)
- **포스트잇 목표** — 오늘의 집중 목표를 포스트잇에 적어 나무 테이블 위에 붙임 (기본값 `멋지게 살기`)
- **배경 5종** — 깔끔 · 카페 · 테라스 · 도서관 · 비 오는 창가 (좌우로 넘기며 전환, 음료 잔 수 누적 기록)
  - 비 오는 창가: 큰 창밖으로 비 오는 골목 풍경, 유리창 위로 빗줄기와 천천히 흘러내리는 빗방울 애니메이션
- **5트랙 ASMR 믹서 + 볼륨 바** — 실제 녹음한 CC0 사운드를 여러 트랙 동시에 켜고 끄며, 0~100 볼륨 슬라이더로 조절
  - 타자 · 책장 넘김 · 필기 · 빗소리 · 재즈

설정(닉네임·배경·볼륨·켜 둔 사운드 조합·음료별 잔 수)은 브라우저 `localStorage`에만 저장되며 서버로 전송되지 않습니다.

## 로컬 실행

```bash
# 저장소 루트에서
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 접속
```

## 파일 구성

```
index.html              앱 전체 (HTML/CSS/JS 인라인, 외부 의존성 없음)
assets/
  cafe-exterior.webp    입구 카페 외관 (가로형 알파 컷아웃 — 담쟁이·알전구, 왼쪽 자전거, 오른쪽 Jinny_us 입간판)
  drink-*.webp          음료 6종 스티커 이미지
  bg-*.webp             배경 5종 (bg-rainy.webp = 비 오는 창가)
  asmr-*.mp3            ASMR 4트랙 (타자·책·필기·빗소리)
  bgm-terrace.mp3       재즈 BGM 루프
```

모든 자산은 `assets/...` 상대 경로로 참조하므로 GitHub Pages 같은 정적 호스팅에서 그대로 동작합니다.

## 음원 라이선스 (Freesound, Creative Commons 0)

ASMR 음원 4트랙은 Freesound의 **CC0(퍼블릭 도메인)** 실제 녹음을 받아 루프·정규화 후 모노 MP3로 재인코딩한 것입니다. CC0는 출처 표기 의무가 없지만 아래에 기록해 둡니다.

| 앱 파일 | 원본 (Freesound) | 저자 | 설명 |
|---|---|---|---|
| `assets/asmr-typing.mp3` | [#757638 Mechanical Keyboard Typing](https://freesound.org/people/eclectic-kitty/sounds/757638/) | eclectic-kitty | 커스텀 기계식 키보드 타건음 |
| `assets/asmr-page.mp3` | [#482712 PagesTurning.wav](https://freesound.org/people/shelbyshark/sounds/482712/) | shelbyshark | 오래된 책의 책장 넘김 |
| `assets/asmr-pen.mp3` | [#397282 Writing with Fountain Pen Nib](https://freesound.org/people/black_trillium/sounds/397282/) | black_trillium | 만년필 닙으로 종이에 필기 |
| `assets/asmr-rain.mp3` | [#849800 Rain in Munich Westpark](https://freesound.org/people/myLoop/sounds/849800/) | myLoop | 뮌헨 공원 나무 아래의 빗소리 |
| ~~`assets/asmr-fire.mp3`~~ (미사용) | [#536935 Campfire.wav](https://freesound.org/people/Defaultv/sounds/536935/) | Defaultv | 모닥불 소리 — v8에서 앱에서 제외되어 파일은 포함되지 않음 |

`assets/bgm-terrace.mp3`(재즈 피아노 루프)는 v6부터 쓰던 기존 자산입니다.

## 디자인 메모

- 감열지 영수증·크라프트 컵홀더, 오후 햇살 드는 파스텔 카페 창가, 스티커 콜라주 스크랩북 중 **스티커 콜라주 카페** 콘셉트
- 크림색 종이 바탕 위에 버터·민트·블러시·하늘 파스텔 조각, 두꺼운 검정 잉크 테두리와 오프셋 그림자
- 실사 음료는 흰 다이컷 스티커로, 캐릭터·배경은 점눈 두들 그림으로
- 글꼴: Jua · Kirang Haerang · Gaegu · JetBrains Mono · Pretendard (사용자 기기에 있을 때 적용, 없으면 시스템 글꼴로 대체)
