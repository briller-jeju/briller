# 제주 브리에 (Briller) 모바일 소개 페이지

제주시 노형동 1:1 프라이빗 뷰티 살롱 **제주 브리에(Briller)** 의 모바일 우선 소개 사이트입니다.
인스타그램 프로필(`@briller_eyebrows`) 링크용으로 쓰이며, GitHub Pages로 배포됩니다.

- 주소: https://dhkswnwl-star.github.io/briller/
- 구성 파일: `index.html` (HTML · CSS · JS 모두 한 파일에 포함, 외부 의존성은 웹폰트뿐)

## 자주 바꾸는 내용 (index.html 하단 `<script>` 안 `SITE_CONFIG`)

| 바꾸고 싶은 것 | 수정 위치 |
|---|---|
| 이번 달 이벤트 팝업 문구·버튼 | `SITE_CONFIG.event` (`title`, `description`, `perks`, `primary`, `secondary`) |
| 팝업을 다시 띄우고 싶을 때 | `SITE_CONFIG.event.id` 값을 새로 바꾸면 ‘오늘 하루 보지 않기’가 초기화됩니다 |
| 팝업 끄기 | `SITE_CONFIG.event.enabled = false` |
| 12월 휴무일 표시 | `SITE_CONFIG.calendar.closedDays` 에 `'2026-12-25'` 형식으로 추가 |
| 달력 기준 월 | `SITE_CONFIG.calendar.year` / `month` |
| 주소 | `SITE_CONFIG.address` (지도·전화 링크는 HTML 본문의 `href` 도 함께 수정) |

## 시술 메뉴·가격 수정

`index.html` 의 `id="priceList"` 안 `<li class="price-item" data-cat="...">` 항목을 수정합니다.
`data-cat` 값: `lash`(속눈썹펌) · `brow`(눈썹·브로우) · `set`(세트) · `semi`(반영구·회원권)

## 배포

`main` 브랜치에 변경 사항을 push하면 GitHub Pages에 자동 반영됩니다 (보통 1~2분 소요).
