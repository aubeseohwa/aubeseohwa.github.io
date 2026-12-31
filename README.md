# 오브서화(Aube Seohwa) 웹사이트

식전영상 · 웨딩포스터 스튜디오 **오브서화**의 모바일 우선 정적 웹사이트입니다.
노션 공개 페이지(https://aubeseohwa.notion.site/aubeseohwa)의 실제 내용을 바탕으로 제작했습니다.

## 파일 구성 (7개 페이지)

- `index.html` — 홈. 상단 히어로는 둥근 타원 경계(링) 없이 모서리·대각선 방향으로 넓게 퍼지는 심리스 그라데이션(기본 `linear-gradient(135deg, …)` 더스티 핑크 `#E8C6D0` → 로즈 모브 `#D6A0B0` → 펄 화이트 `#F8EFF2`·`#FFFFFF` + 반경 150% 좌하단 로즈 모브 코너 글로우 + 반경 125% 우상단 펄 화이트 코너 글로우 — 중심에 놓인 방사형(타원) 그라데이션은 없음)과 SVG 종이 그레인(soft-light, opacity .20), 하단 72px 순백 페이드(`.hero::after`) 배경 정가운데에 **Monsieur La Doulaise** 캘리그라피 스크립트 `Aube Seohwa` **1줄** 워드마크와, 그 주변을 감싸는 손그림 캘리그라피 정하트 프레임(굵기 강약이 있는 테이퍼드 스트로크의 표준 비율 1.05:1 닫힌 하트 — 중앙 노치에서 둥근 양쪽 로브를 지나 아래 뾰족한 꼭짓점까지 한 붓으로 이어지고, 글자가 하트 좌우 경계를 살짝 가로지르며 하트 선은 글자 주변에서 knockout gap으로 끊김)과, 하트를 대각선(약 150°, -30°의 반대 방향인 우상단 → 좌하단)으로 꿰뚫는 큐피드 화살(가늘게 이어지는 화살대 + 우상단 하트 바깥으로 뻗은, 뒤로 부드럽게 휘어지는 유선형 깃털 날개 3단 + 좌하단 하트 바깥으로 뻗은 날렵한 세모 화살촉, 글자 뒤로 지나가는 구간은 같은 knockout gap, 하트 테두리와 교차하는 두 지점은 화살대 주위로 살짝 gap)을 한 알파 마스크에 담아 포토샵 Inner Bevel & Emboss를 입힌 투명 PNG 워드마크(`.hero-script` — `<img class="hero-script" src="assets/hero-script-emboss.png" width="1600" height="1010" alt="" aria-hidden="true">`, 데스크톱 `width: clamp(340px, 38vw, 540px)` / 모바일 `clamp(250px, 86vw, 350px)`, CSS `filter`·`text-shadow`·`box-shadow` 없음, 캡션 없이 워드마크 단독)만 놓은 히어로입니다(`min-height: clamp(360px, 56svh, 520px)`). 이전 히어로 로고 이미지(`.hero-logo`, `assets/hero-logo-emboss.png`)와 Pinyon Script 텍스트 워드마크는 넣지 않습니다. 구름·얼룩 번짐(`.hero-clouds`, `.hero::before`)은 없습니다. 에디토리얼 텍스트·점선·도트·세로 메뉴는 없고, 페이지 이동은 헤더 햄버거 드로어로 합니다. 그 아래 `NEW ARRIVALS` 신상품 쇼케이스가 있습니다. 신상품은 `<script>`의 `NEW_PRODUCTS` 배열로 렌더링되며(1개면 가운데 정렬된 컴팩트 카드 — 데스크톱 560px 가로형 / 모바일 310px 세로형, 2개면 2열(최대 760px), 3개 이상이면 3열(최대 1040px) 그리드), 카드를 누르면 `products.html?product=<id>`로 이동해 해당 상품 상세 모달이 자동으로 열립니다.
- `announcement.html` — 공지 · Announcement. 오브서화 소개(바로 보이는 섹션), 예약 현황 확인 및 상담 시간 안내(카드), 2026 하반기 이벤트 2종(게시판 아코디언 — 클릭 시 펼쳐짐).
- `notice.html` — 유의사항 · Notice. 주문 및 제작 과정 9단계 & 예약금 입금 확인 순서 안내 & 평균 소요 기간 4종, 제작 전 유의사항 8개 섹션(아코디언), 하단 FAQ 링크.
- `faq.html` — 자주 묻는 질문 · FAQ. FAQ 40문항(아코디언).
- `products.html` — 상품 소개 · Products. 웨딩 포스터 상세 모달은 `제품 정보 → 기본 제공 → 제품 설명 → 옵션별 가격 안내(금액 분홍 강조) → 동시 제작 할인 → 샘플 미리보기(2열 4행 · 3:4 인스타그램 피드 조합 목업 8장) → 디자인 카피 경고 → 꼭 확인해 주세요 → 카카오톡으로 문의` 순서입니다. 상품 14종 전체(신규 5종 중 4종은 `상담 문의 · 준비 중` 플레이스홀더 카드, `합성 작업`은 `상담 문의` 배지 + `₩5,000~`·`난이도별 상이 · 상담 문의` 가격과 `assets/product-composite-work.jpg` 대표 썸네일(1280×720, 16:9)), 5개 카테고리 필터 칩(`전체` · Photo · Propose · Wedding · Present · Baby)과 정렬 토글(`인기순` = `PRODUCTS`에 정리된 순서, `가격이 낮은 순`, `가격이 높은 순` — 표시 가격 기준, 모든 모드에서 `hidden` 상품은 제외하고 `soon`(준비 중) 상품은 맨 아래), 제품 상세 모달. 카드·모달 이미지 영역은 영상 상품과 플레이스홀더 카드 16:9(1920×1080) 비율이며, `portrait: true`인 웨딩 포스터 4종·땡큐 카드는 원본 이미지 비율 그대로 여백 없이 표시합니다. 가격은 끝에 `~`(예: `₩150,000~`)를 붙이고 카드·모달 모두 `자세히 보기`/`카카오톡으로 문의` 버튼만 둡니다.
- `portfolio.html` — 샘플 확인 · Portfolio. 카테고리 탭(`식전영상` 54개 · `영상청첩장` 4개 · `영상포스터` 5개, 총 63개)과 정렬 토글(`최신순` = 번호 내림차순, `인기순` = `pop` 내림차순), 샘플 카드(썸네일 `loading="lazy"` · `NO.XX` + 재생 아이콘 · 디자인 / 사용한 음원 / 사용한 파일 개수 / 영상 총 길이 4줄 · `영상 · 릴스 보기 →`)와 상세 모달(미리보기 영상 재생 + 인스타그램 릴스 카드, 릴스가 없는 샘플은 릴스 영역 숨김). 노션 원본 페이지 버튼은 없습니다. 데이터는 페이지 하단 `<script>`의 `SAMPLES` 배열에 있습니다.
- `reviews.html` — 리뷰 확인 · Reviews. 노션 후기 페이지의 전체 후기 290개 카드(2025.10.02~2026.12.22)와 `최신순`/`오래된 순` 정렬 토글. 데스크톱은 두 열 메이슨리(`.reviews.is-cols`), 모바일은 한 열 목록.
- `assets/logo.png` — 오브서화 로고 (흰 장미)
- `assets/logo-wordmark-black.png` — 상단 헤더용 가로형 워드마크 로고 (투명 배경, `#1E1D1B` 블랙, 1469×304).
- `assets/hero-script-emboss.png` — 첫 화면 히어로 중앙 워드마크용 고해상도 투명 PNG (1600×1010, RGBA). Google Fonts `Monsieur La Doulaise`로 `Aube Seohwa`를 한 줄로 렌더한 3200×2020 마스터 알파 마스크에, 같은 마스터 안에 캘리그라피 정하트 프레임(닫힌 하트 1개, 폭:높이 ≈ 1.05:1 — 글자 폭 2450px 기준 하트 폭 1900px, 굵기 2~46px @3200의 테이퍼드 스트로크가 중앙 노치에서 둥근 양쪽 로브를 지나 아래 꼭짓점까지 매끈하게 이어짐)과 큐피드 화살(약 150° 대각선 = -30°에서 180° 반전, 우상단 깃털 꼬리 → 좌하단 화살촉, 화살대 두께 약 10px, 화살대 끝 양옆을 감싸며 뒤로 부드럽게 휘어지는 유선형 깃털 날개 2장 — 길이 약 340px·반높이 약 62px의 매끈한 제비꼬리형 실루엣 안에서 가늘고 또렷한 대각선 홈(cutout) 2개로 3단 평행사변형 깃털 조각으로 나뉨 —, 그리고 길이 약 175px·반폭 약 46px의 날렵한 이등변 세모 화살촉(직선 엣지, 뒷면은 아주 미세한 5° V각))을 수식 기반 variable-width cubic Bezier 리본·폴리곤으로 직접 그려 넣고, 글자와 하트·화살 전체에 포토샵 Inner Bevel & Emboss를 적용했습니다. 글자와 가까운 하트 선·화살대는 기존과 같은 knockout gap(표시 폭 540px 기준 5px 설정)으로 끊어 글자가 깨끗하게 읽히고(화살대는 글자 뒤로 지나가는 느낌), 화살대가 하트 테두리를 뚫는 두 지점은 하트 선을 약 2.5px(표시 폭 540px 기준) 끊어 교차를 깔끔하게 처리했습니다. 화살은 우상단 하트 바깥으로 깃털이, 좌하단 반대편 바깥으로 화살촉이 뻗어 나오며 캔버스 밖으로 잘리지 않습니다(마스터 여백 좌 371 · 상 80 · 우 304 · 하 105px). 글자 본체는 반투명(`alpha ≈ 0.20~0.22`)이라 뒤의 로즈 모브 그라데이션과 그레인이 비치고, 좌상단 안쪽 테두리는 순백 하이라이트, 우하단 안쪽 테두리는 깊은 로즈 모브(`#7E3852`) 음영입니다(외곽으로 번지는 그림자 없음). Monsieur La Doulaise는 헤어라인이 아주 얇아 가독성을 위해 글리프를 미세하게 살짝 두껍게(마스터 3200px 기준 반경 5px) 렌더링했습니다. 생성 스크립트는 `tmp/aube152/make_emboss_v2.py`(아트워크 벡터 `tmp/aube152/hero_art_v2.py` — 큐피드 화살 확장은 aube153, 화살 방향 반전은 aube154, 세모 화살촉·깃털 재작성은 aube155, 리본 유틸은 `tmp/aube152/hero_art.py` 공용)이며, `index.html`의 `.hero-script` 안에 `<img src="assets/hero-script-emboss.png" width="1600" height="1010" alt="" aria-hidden="true">`로 들어갑니다.
- `assets/hero-logo-emboss.png` — 이전 첫 화면 히어로 중앙 로고용 포토샵 베벨&엠보 투명 PNG 워드마크 (1469×304, RGBA). 지금은 쓰이지 않지만 파일은 남겨 둡니다.
- `assets/hero-bride.png` — 브랜드 소개(About) 포트레이트 (베일 쓴 신부, 흑백)
- `assets/cover.png` — 브랜드 소개(About) 상단 배너 이미지 (샹들리에, 흑백)
- `assets/product-*.jpg` — 노션 제품 카드 썸네일 10종 + 식전영상 프리미엄 새 썸네일 `product-04-premium-no53.jpg` (NO.53 프리미엄 오프닝에서 상단 ETERNAL 스탬프가 반듯하게 완성된 5.6초 장면을 레터박스 없이 16:9로 추출, 1024×576)
- `assets/kakao-envelope.png` — 우하단 플로팅 카카오톡 문의 버튼용 흰색 레이스·진주 편지 봉투 (투명 배경 PNG, 536×328)
- `assets/intro-*.jpg` — 식전영상 상세 모달 ‘신랑·신부 소개 구간 구성’ 예시 4종 (신랑·신부 단독, 커플, 어린 시절 폴라로이드)
- `assets/dating-3cut-3.jpg` · `assets/wedding-3cut-1.jpg` · `assets/wedding-3cut-3.jpg` · `assets/wedding-3cut-4.jpg` · `assets/video-vertical-1~2.jpg` — ‘연애 사진 구성’ · ‘웨딩 사진 구성’ · ‘동영상 파일 구성’ 예시 이미지 (1920×1080) · `assets/wedding-3cut-2.jpg`는 ‘웨딩 3컷 콜라주 예시’에서 제외되어 현재 미사용
- `assets/ending-1.jpg` · `assets/ending-2.jpg` — 식전영상 상세 모달 ‘엔딩 디자인’ 예시 이미지 2종 (1920×1080, JPEG 품질 90 progressive)
- `assets/wide-sample-1.jpg` · `assets/wide-sample-2.jpg` — 식전영상 상세 모달 ‘가로 와이드(긴 화면) 제작 안내’ 예시 2종 (노션 No.31·No.66 영상의 00:00.0 첫 프레임 — 상단 WELCOME 스탬프가 기울지 않고 반듯한 지점 — 에서 추출, 3840×1516·3840×1250)
- `assets/vertical-no103-*.jpg` · `assets/vertical-no125-*.jpg` · `assets/vertical-no89-*.jpg` · `assets/vertical-no129-*.jpg` — 식전영상 상세 모달 ‘특수 비율(세로 · 정방형) 제작 안내’ 샘플의 오프닝(좌) · 3컷 콜라주(우) 이미지 (No.103 768×768, No.125 1280×960, No.89 2560×4880, No.129 2080×3360)
- `assets/reel-thumb-1~3.jpg` — ‘웨딩 사진 구성’ 비포·애프터 릴스 3종의 인스타그램 공개 커버 썸네일 (360×640, 9:16) · `assets/reel-thumb-4.jpg`는 이전 가로 동영상 릴스용으로 남아 있음(현재 미사용)
- `assets/video-horizontal-no07.mp4` — 식전영상 상세 모달의 ‘가로 형태 동영상’ 확대 예시용 짧은 발췌 클립 (노션 No.07 02:39–03:38, 59초, 1280×720 H.264 + AAC, faststart, 약 18MB)
- `assets/video-horizontal-sample.mp4` — 식전영상 상세 모달의 ‘가로 형태 동영상’ 확대 예시용 짧은 발췌 클립 (노션 No.124 00:00–01:35, 95초, 1280×720 H.264 + AAC, faststart, 약 28MB) — 가로 예시 항목에서 `video-horizontal-no07.mp4` 바로 아래에 배치
- `assets/video-4x3-sample.mp4` — 식전영상 상세 모달의 ‘4:3 비율 조절 예시’용 짧은 발췌 클립 (노션 No.126 02:36–02:50, 14초, 1920×1080 H.264 + AAC, faststart, 약 9MB)
- `assets/samples/{film|invite|poster}-{번호}-thumb.jpg` — 샘플 63개 대표 썸네일 (16:9는 1280×720, 특수 비율은 원본 비율 유지, JPEG 품질 82 progressive, 합계 약 6.8MB)
- `assets/samples/{film|invite|poster}-{번호}.mp4` — 샘플 63개 모달 미리보기용 H.264 + AAC 64k 압축본 (16:9는 1280×720, 특수 비율은 원본 비율 유지, `+faststart`, 63개 합계 약 600MB, 평균 약 9.5MB)
- `assets/samples/{film|invite|poster}-{번호}-reel-{n}.jpg` — 각 샘플 노션 페이지의 인스타그램 릴스 커버 썸네일 (360×640, 9:16, 총 161장)
- `assets/wedding-poster-sample-1~8.jpg` — `products.html` 웨딩 포스터 상세 모달 ‘샘플 미리보기’ 8장 (노션 웨딩 포스터 샘플의 인스타그램 피드용 조합 목업: 1 = NO.01 6컷, 2 = NO.03 6컷, 3 = NO.11 4컷, 4 = NO.04 6컷, 5 = NO.16 6컷, 6 = NO.18 4컷, 7 = NO.12 6컷, 8 = NO.20 6컷 → 3:4 비율 960×1280, JPEG 품질 88~92 progressive, 194~769KB; 프레임 `.m-psample-frame`은 `aspect-ratio:3/4`로 잘림 없음). 1 · 6 · 7 · 8 = `메인 포스터 조합`(7 = NO.12는 메인 포스터만 6컷 — 단색 포스터는 별도 `NO12_3.png`), 2 ~ 5 = `메인 + 단색 조합`
- `products.html` 상세 모달의 `priceTable`(웨딩 포스터 `옵션별 가격 안내` · 축가영상 `가격 및 옵션` · 합성 작업 `난이도별 가격표`)은 `priceTable()` 렌더러가 `20,000원 — 설명` 형식에서 금액만 `.m-ptable-price`(분홍 `#B86B7E` · bold)로 강조하고 설명은 `.m-ptable-note`(muted)로 표시합니다(모바일은 금액 아래, 데스크톱은 금액 옆).

7개 페이지 모두 HTML + CSS + JS를 각 파일 안에 인라인으로 담고 있어 외부 의존성이 없습니다(Google Fonts 제외).
폰트는 한글 명조체 Gowun Batang, 영문 세리프·숫자용 Cormorant Garamond, 로고 워드마크용 라운드 서체 Baloo 2(모두 Google Fonts)를 불러옵니다. 첫 화면 히어로의 `Aube Seohwa` 캘리그라피는 **Monsieur La Doulaise**(Google Fonts, OFL)로 렌더링해 `assets/hero-script-emboss.png` 이미지로 넣어 두었으므로 이 폰트는 웹폰트로 불러오지 않습니다.
한글 제목·본문은 Gowun Batang, 영문 라벨·가격·날짜는 Cormorant Garamond로 표시되며, 인터넷이 없는 환경에서는 시스템 폰트로 자동 대체됩니다.

디자인은 순백색 바탕의 미니멀·큐트 에디토리얼 컨셉입니다. 주요 텍스트·버튼은 블랙/딥차콜(#1E1D1B), 파스텔 핑크·블루·민트·옐로우는 일러스트·아주 연한 태그에만 사용합니다.
모든 페이지가 같은 상단 고정 헤더(가로형 워드마크 이미지 `assets/logo-wordmark-black.png`, 인스타그램·카카오톡 아이콘), 왼쪽 슬라이드 드로어, 우하단 플로팅 카카오톡 문의 봉투 버튼(`assets/kakao-envelope.png`)을 공유합니다.
드로어에서 현재 열려 있는 페이지의 행에는 연핑크(`is-home`) 하이라이트가 들어가며, 로고와 드로어의 `[ HOME ]`을 누르면 `index.html`로 이동합니다.

## 무료 호스팅 배포 방법

### GitHub Pages
1. GitHub에 새 저장소(public)를 만듭니다.
2. 이 폴더(`aubeseohwa-site`)의 내용물(`index.html`, 6개 서브페이지 HTML, `assets/`, `README.md`)을 저장소 루트에 업로드합니다.
3. 저장소 → **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root)** 를 선택하고 저장합니다.
4. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/` 에서 확인할 수 있습니다.

### Cloudflare Pages
1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages → Upload assets** 를 선택합니다.
2. `aubeseohwa-site` 폴더를 통째로 드래그해 업로드합니다.
3. 프로젝트 이름만 정하면 `https://<프로젝트>.pages.dev` 주소가 즉시 발급됩니다.

## 수정 시 참고

- 제품 가격·구성·이벤트·후기·FAQ 데이터는 각 페이지 하단의 `<script>` 안에 정리되어 있습니다: `products.html`의 `PRODUCTS`, `index.html`의 `NEW_PRODUCTS`, `faq.html`의 `FAQ`, `reviews.html`의 `REVIEWS` 배열.
- 새 상품을 첫 화면에 올리려면 `index.html`의 `NEW_PRODUCTS` 배열에 상세 모달의 `id`(예: `cheering-video`)를 포함한 항목을 추가하면 됩니다. 쇼케이스 카드가 연결하는 `products.html?product=<id>` 주소를 열면 해당 상품의 상세 모달이 자동으로 열립니다.
- 헤더·드로어·플로팅 카톡 버튼·문의 섹션·푸터 마크업과 스타일은 7개 파일에 각각 들어 있으므로, 한 곳을 고치면 나머지 6개 파일도 같은 내용으로 맞춰 주세요.
- 페이지 간 이동은 상대 경로(`index.html`, `announcement.html`, `notice.html`, `products.html`, `portfolio.html`, `reviews.html`, `faq.html`)입니다. 파일 이름을 바꾸면 7개 파일의 드로어 메뉴와 `index.html` 허브 링크를 함께 고쳐 주세요.
- 카카오톡 채널 링크는 `http://pf.kakao.com/_LxoGxiG/chat`, 인스타그램 링크는 `https://www.instagram.com/aube.seohwa?fqnt=NHQ4M3g4MDcxcjZr&utm_source=qr` 입니다.
- 샘플 영상 전체는 노션에 업로드된 파일(서명 URL이 만료됨)이라 원본 전체를 직접 임베드하지 않습니다. `portfolio.html`은 등록된 샘플 63개의 저용량 압축 미리보기(`assets/samples/*.mp4`)를 모달 안에서 바로 재생하고 인스타그램 릴스 카드를 함께 보여줍니다. 모달에 노션 원본 페이지 버튼은 두지 않습니다. (`products.html`에는 샘플·노션 원문 링크 버튼을 두지 않으며, `PRODUCTS` 배열의 `sample`·`notion`·`link` 값은 현재 화면에 쓰이지 않습니다.) 다만 식전영상 상세 모달의 ‘동영상 파일 구성’에는 노션 No.07 영상의 02:39–03:38 구간을 잘라 만든 `assets/video-horizontal-no07.mp4`, 노션 No.124 영상의 00:00–01:35 구간을 잘라 만든 `assets/video-horizontal-sample.mp4`(둘 다 캡션 `가로 동영상 확대 예시` 공통), 노션 No.126 영상의 02:36–02:50 구간만 잘라 만든 `assets/video-4x3-sample.mp4` 클립을 직접 재생하도록 넣어 두었습니다.
- 내용을 바꾼 뒤에는 브라우저의 모바일 화면(390px 전후)과 데스크톱 화면에서 가로 스크롤이 생기지 않는지 확인해 주세요.
