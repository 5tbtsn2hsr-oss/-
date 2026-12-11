# hyezziii__ 웨딩 기록 (Wedding & Newlywed Home Log)

결혼준비부터 신혼집·가전 준비까지 혼자서도 놓치지 않게 도와주는 **무료 공용 웹페이지**입니다.
설치나 회원가입 없이 브라우저로 열어 쓰고, 기록은 각자 브라우저(localStorage)에만 저장됩니다.

by **@hyezziii__** · [Instagram](https://www.instagram.com/hyezziii__/) / [Threads](https://www.threads.com/@hyezziii__) / [Blog](https://blog.naver.com/hyezziii__)

🔗 **사용 주소**
- 허브: https://5tbtsn2hsr-oss.github.io/-/
- 결혼준비 체크리스트 · 웨딩 플래너: https://5tbtsn2hsr-oss.github.io/-/checklist/
- 웨딩홀 투어 비교노트: https://5tbtsn2hsr-oss.github.io/-/hall/
- 신혼집 임장 비교노트: https://5tbtsn2hsr-oss.github.io/-/home-tour/
- 가전 · 가구 체크리스트: https://5tbtsn2hsr-oss.github.io/-/appliances/

## 페이지 구성

네 도구는 **서로 독립된 페이지**입니다. 각 페이지는 자기 기록만 저장하고, 저장 키도 따로 씁니다.

| 페이지 | 경로 | 저장 키 | 내용 |
| --- | --- | --- | --- |
| 허브 | `/` | — | 네 페이지로 이동하는 카드 4개 |
| 웨딩 플래너 | `/checklist/` | `wedding-checklist.data.v1` | 예산·실지출 대시보드, D-day, 10단계 111항목, 신혼여행 준비, 예약 캘린더 |
| 웨딩홀 투어 비교노트 | `/hall/` | `wedding-hall.data.v1` | 상세 8개 섹션 + 7항목 별점 + 추가/할인 항목, 한눈에 비교표, 견적·축의금 계산 |
| 신혼집 임장 비교노트 | `/home-tour/` | `home_tour_houses_v1` · `home_tour_contract_v1` | 후보 집별 입지·하자·실측·만족도 기록, 항목별 현장 메모, 한눈에 비교표, 계약·대출 체크 |
| 가전 · 가구 체크리스트 | `/appliances/` | `home_furn_custom_v1` · `hf_item_extra_v1` · `hf_chk_*` | 품목별 다중 견적 비교(제품명·구매처·금액), 선택 금액 합계, 견적 비교표 |

## 공유 카드

`og-cover.png`(1200×630)를 OG 이미지로 쓰고, 페이지마다 `<title>` · `meta description` · OG/Twitter 태그에 **hyezziii__ 웨딩 기록** 정체성을 담았습니다.
인스타그램·스레드·블로그 프로필 링크에 이 주소를 걸면 미리보기 카드가 함께 보입니다.

## 개인정보

- 서버가 없습니다. 입력한 내용은 그 브라우저의 localStorage에만 남고 어디로도 전송되지 않습니다.
- 브라우저 기록/사이트 데이터를 지우면 함께 사라지므로, 중요한 시점에는 JSON으로 백업해 두세요.
- 공용 페이지이므로 다른 사람의 기록은 보이지 않고, 내 기록도 다른 사람에게 보이지 않습니다. 페이지마다 각각 따로 저장됩니다.

## 기술

정적 HTML + CSS + Vanilla JS, 의존성 없음. 외부 CDN·웹폰트·트래커를 쓰지 않고, 모든 확인창은 페이지 안 인라인 UI로 처리합니다.
GitHub Pages(`main` 브랜치 루트)로 배포됩니다.
