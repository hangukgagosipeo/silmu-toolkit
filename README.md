# 실무·생활 무료 툴킷 (silmu-toolkit)

설치도, 서버도, 회원가입도 없이 브라우저에서 바로 쓰는 실무 계산·문구 도구 모음입니다.
모든 입력값과 파일은 서버로 전송되지 않고 브라우저 안에서만 처리됩니다.

**대표 주소 → https://silmu-toolkit.netlify.app/**
**미러(GitHub Pages) → https://hangukgagosipeo.github.io/silmu-toolkit/**

## 언어

| 언어 | 주소 | 통화·세법 기준 |
| --- | --- | --- |
| 🇰🇷 한국어 | `/` | KRW · 부가세 10%, 3.3% 원천징수 |
| 🇺🇸 English | `/en/` | USD · Sales Tax, 1099 reserve |
| 🇮🇩 Indonesia | `/id/` | IDR · PPN 11%, PPh Final 10%, PPh 21 |
| 🇯🇵 日本語 | `/ja/` | JPY · 消費税 10%/8%, 源泉徴収 10.21% |
| 🇨🇳 中文 | `/zh/` | CNY · 增值税 6/9/13%, 劳务报酬个税 |

모든 페이지 상단의 언어 바와 내부 링크는 상대경로(`./en/`, `../ja/` 등)라서
Netlify(루트 `/`)와 GitHub Pages(`/silmu-toolkit/`) 어디에 올려도 그대로 동작합니다.

## 들어 있는 도구

| 탭 | 기능 |
| --- | --- |
| 🏢 임대 정산·연체 | 월 임대료·부가세·연체일수·약정이율로 총 청구액과 연체이자, 보증금 공제 후 잔액 계산 및 정산 문구 복사 |
| ✉️ 정중 문자 생성 | 입금 미확인·미납 독촉·계약 갱신·민원 회신 문구를 상대방·금액·기한에 맞춰 생성 |
| 🧾 세금·3.3%·부가세 | 부가세 10% 계산·역산, 3.3% 원천징수 실수령액, 임대수익률 계산 |
| 🛠️ 이미지·글자수 | 이미지 용량 줄이기(JPG 압축·리사이즈), 글자수·공백 제외·EUC-KR 바이트(SMS/LMS) 계산 |

### 단독 페이지 도구

| 주소 | 기능 |
| --- | --- |
| `/tools/year-end-tax/` | 2026년 귀속 연말정산 신용카드·체크카드·현금영수증 소득공제 시뮬레이터 — 25% 문턱, 결제수단·사용처별 공제율, 2026년 자녀 수별 기본한도, 추가한도, 예상 절세액, 12월 맞춤 액션 |
| `/tools/pension-tax-credit/` | 2026년 귀속 연말정산 연금저축·IRP 세액공제 계산기 — 연금저축 600만·합산 900만·ISA 전환 +300만 한도, 16.5%/13.2% 공제율, 예상 환급액, 12월 막차 추가 납입 여력, 산출세액 한도, 중도해지 16.5% 환수 안내 |
| `/tools/housing-tax-deduction/` | 2026년 귀속 연말정산 월세·주택자금 공제 계산기 — 월세 세액공제 15%/17%(연 1,000만원)와 무주택·세대주·전입신고 요건 진단, 주택청약 300만×40%·전세대출 40%(합산 400만)·주담대 이자(600만~2,000만) 소득공제, 예상 절세액, 월세 현금영수증 소득공제와의 비교 |
| `/prompts/` | 실무 AI 프롬프트·문서 템플릿 팩 Vol.1 쇼케이스 — 무료 샘플 3종 인터랙티브 체험(변수 입력 → 프롬프트 완성·복사), 포함 30종 목록, 가격·구매 버튼 자리(판매처 링크는 `prompts/index.html`의 `PURCHASE_LINKS`에 넣으면 바로 판매) |

## 구성

```
index.html            한국어 (루트)
tools/year-end-tax/index.html  연말정산 카드 소득공제 시뮬레이터 (한국어 단독 페이지)
tools/pension-tax-credit/index.html  연말정산 연금저축·IRP 세액공제 계산기 (한국어 단독 페이지)
tools/housing-tax-deduction/index.html  연말정산 월세·주택자금 공제 계산기 (한국어 단독 페이지)
prompts/index.html    프롬프트·템플릿 팩 Vol.1 쇼케이스 (샘플 3종 체험)
en/index.html         English (USD)
id/index.html         Bahasa Indonesia (IDR)
ja/index.html         日本語 (JPY)
zh/index.html         简体中文 (CNY)
robots.txt            검색엔진 수집 + 사이트맵 위치
sitemap.xml           5개 언어 URL + 연말정산·프롬프트 쇼케이스 URL
netlify.toml          Netlify 배포 설정 (publish = ".")
.nojekyll             GitHub Pages에서 Jekyll 처리 없이 그대로 서빙
```

각 페이지는 외부 라이브러리·CDN 없이 CSS·JS를 모두 인라인으로 담은 단일 HTML입니다.
번역본은 한국어 페이지의 CSS·구조(ID 체계)를 그대로 쓰므로, 디자인을 바꿀 때는 5개 파일을 함께 고치면 됩니다.

## 배포

- **Netlify**: 저장소 루트가 그대로 사이트 루트입니다. Git 연동 시 push만으로 재배포되고,
  수동 배포는 이 폴더(`silmu-toolkit/`) 전체를 Netlify Drop에 끌어다 놓으면 됩니다.
- **GitHub Pages**: `main` 브랜치 루트를 그대로 서빙합니다(`/silmu-toolkit/` 하위 경로).

## 로컬에서 보기

`index.html`을 브라우저로 열면 됩니다. 언어별 페이지는 `en/index.html` 등 폴더째 열면 상대경로가 유지됩니다.

## 라이선스

개인·업무용으로 자유롭게 사용하세요.
