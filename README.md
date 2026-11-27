![Fit You](docs/images/cover.png)

# 📌 Fit You — 브랜드 사이즈 추천 위젯 (무신사)

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome_Extension_MV3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

## 📖 프로젝트 소개
이 프로젝트는 **무신사 아우터 상품 페이지에서 사이즈 고민을 줄여 주는 Chrome 확장 프로그램**입니다.

상품 페이지의 "구매하기" 버튼 아래에 추천 위젯을 넣어, 페이지를 벗어나지 않고 그 자리에서 "내 사이즈가 맞을까?"를 판단할 근거를 보여 줍니다.

- 주제: 리뷰 여론과 실측 사이즈표를 활용한 아우터 사이즈 추천
- 기간: 2026.09.02 ~ 2026.10.16
- 브랜드·상품별 리뷰 여론을 −2(작아요) ~ +2(커요) 점수로 계산하고, 평소 입는 사이즈와 구매 이력을 기준으로 사이즈를 추천합니다.

> 무신사 공식 서비스가 아니며, 추천 결과는 참고용입니다.

## 🛠 기술 스택
- **플랫폼**: Chrome 확장 프로그램 (Manifest V3)
- **언어**: JavaScript, HTML, CSS (외부 라이브러리 없음, Shadow DOM 위젯)
- **데이터**: `model/model.json`(브랜드 사이즈 모델), `model/product_lookup.json`(상품 조회표)
- **저장소**: `chrome.storage` (최근 본 상품, 평소 입는 사이즈 등)

## 🚀 실행 방법

### 1️⃣ 저장소 클론
```bash
git clone https://github.com/dudqls4796/Fit-You-widget.git
```

### 2️⃣ 확장 프로그램 페이지 열기
Chrome 주소창에 입력합니다.
```
chrome://extensions
```

### 3️⃣ 개발자 모드 켜기
우측 상단 **개발자 모드**를 켭니다.

### 4️⃣ 확장 프로그램 로드
**압축해제된 확장 프로그램을 로드합니다**를 눌러 클론한 `Fit-You-widget` 폴더를 선택합니다.

### 5️⃣ 무신사 상품 페이지 접속
```
https://www.musinsa.com/products/<상품번호>
```
아우터 상품 페이지의 구매하기 버튼 아래에 위젯이 나타납니다.

## 📂 프로젝트 구조
```bash
📦 Fit-You-widget
 ┣ 📂 assets
 ┃ ┗ 📜 size-guide-generic.svg   # 사이즈 측정 안내 그림
 ┣ 📂 docs/images                # README 이미지 (화면·아키텍처·팀)
 ┣ 📂 icons                      # 확장 아이콘 (16·32·48·128)
 ┣ 📂 model
 ┃ ┣ 📜 model.json               # 브랜드 사이즈 모델
 ┃ ┗ 📜 product_lookup.json      # 상품 조회표
 ┣ 📜 manifest.json              # 권한·콘텐츠 스크립트 등록
 ┣ 📜 content.js                 # 상품 페이지에 주입: 위젯 삽입·사이즈 계산·렌더링
 ┣ 📜 background.js              # 서비스 워커: 모델 로드·무신사 API 요청 중계
 ┣ 📜 outfit-recommendations.js  # 코디·비슷한 상품 추천
 ┣ 📜 widget.html.js             # 위젯 마크업
 ┣ 📜 style.css                  # 위젯 스타일
 ┣ 📜 popup.html / popup.js / popup.css  # 최근 본 상품 팝업
 ┗ 📜 README.md
```

### 데이터 흐름
```mermaid
flowchart LR
    P[무신사 상품 페이지] --> CS[content.js<br/>위젯 삽입 · 사이즈 계산 · 렌더링]
    CS -->|메시지| BG[background.js<br/>서비스 워커]
    BG --> M[(model.json<br/>product_lookup.json)]
    BG --> API[무신사 API]
    CS --> ST[(chrome.storage)]
    PU[popup.html / popup.js] --> ST
```
1. 상품 페이지에 접속하면 `content.js`가 상품 정보와 실측 사이즈표를 읽습니다.
2. `background.js`가 브랜드 사이즈 모델·상품 조회표를 불러오고 무신사 API(리뷰 등) 요청을 중계합니다.
3. `content.js`가 리뷰 점수·실측표·평소 사이즈를 합쳐 추천 사이즈를 계산하고 위젯에 표시합니다.

![시스템 아키텍처](docs/images/architecture.png)

![사이즈 추천 플로우차트](docs/images/flowchart.png)

## 📌 주요 라이브러리
- 없음 (순수 JavaScript)
- Chrome Extension API: `chrome.storage`, `chrome.runtime` 메시지

## ✨ 주요 기능
- 리뷰 여론 점수(−2 ~ +2) + 평소 입는 사이즈·구매 이력 기준 사이즈 추천
- 상품 실측 사이즈표를 읽어 cm 단위 비교 근거 제시
- 번호 사이즈(`1`~`4`)는 상품별 실측표 기반 매핑 우선, 구분이 안 되면 기존 매핑 + 근사값 표시
- `F`/`FREE`·`ONE SIZE`는 M/L로 바꾸지 않고 실제 판매 라벨 그대로 표시
- 계산된 사이즈가 판매 목록에 없으면 다른 사이즈로 대체하지 않고 경고와 판매 사이즈 목록 표시
- "평소 입는 사이즈"·핏·비교 기준 변경 시 즉시 재계산
- 확장 아이콘 팝업에서 최근 본 상품 목록 확인

## 📸 실행 화면
**위젯 기본 화면** (리뷰가 부족한 상품은 브랜드·카테고리 경향으로 예측)

![위젯 기본 화면](docs/images/screen-01-default.png)

**실제 후기 기반 화면** (후기가 충분한 상품은 실제 후기 점수 반영)

![실제 후기 기반 화면](docs/images/screen-02-reviews.png)

**핏·비교 기준 변경** (판매하지 않는 사이즈는 대체하지 않고 경고)

![핏·비교 기준 변경](docs/images/screen-03-fit-compare.png)

**실제 판매 사이즈 표시** (`FREE`·`ONE SIZE` 원문 표시)

![실제 판매 사이즈 표시](docs/images/screen-04-free-size.png)

## 👩‍💻 개발자
| 이름 | 역할 |
|---|---|
| 이영빈 (팀장) | 프로젝트 총괄, 기획·백엔드 |
| 임정현 | 데이터 수집, Selenium 크롤링 |
| 윤영남 | 데이터 전처리, 분석 |
| 홍지민 | 프론트엔드, UI |
| 최아영 | 프론트엔드, 기획 |
| 김현수 | UI, 테스트 |

## ⚠️ 유의사항
- 무신사 공식 서비스가 아니며, 추천 결과는 참고용입니다.
- 무신사 페이지 구조가 바뀌면 동작이 달라질 수 있습니다.
