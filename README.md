# AutoFlow — B2B 업무 자동화 대행 허브

> 반복 업무는 자동화하고, 사람은 영업만 하세요.

**Live:** https://lightpia74.github.io/autoflow-b2b/

세금계산서·견적, 쇼핑몰 주문·송장, 공공입찰·리드 수집, 숏폼·SNS 자동 발행을 대행하는 B2B 업무 자동화 허브의 단일 HTML 랜딩 페이지입니다. 외부 요청 0, 빌드 도구 0 — `index.html` 하나로 동작합니다.

## 기능

- **즉시 ROI 계산기** — 담당 인원·1일 반복시간·월 근무일·시간당 인건비·자동화 절감률·구축 견적·월 유지비를 조정하면 월 절감 시간, 월 절감 인건비, 투자 회수 기간, 1년 순절감, 1년 ROI와 도입 전/후 비용 막대가 실시간 계산됩니다.
- **업종별 패키지 견적 시뮬레이터** — 7개 업종(제조·도매·B2B, 쇼핑몰·이커머스, 건설·인테리어, 공공입찰·B2G, 병원·학원·서비스, 크리에이터·스몰브랜드, 기타), 자동화 모듈 8종, 규모(소/중/대), 일정(일반/급행 15%), 기존 프로그램 연동 수를 고르면 예상 견적 범위(50만~300만 원대, VAT 별도)·구축 기간·권장 패키지(Starter/Growth/Scale)가 즉시 산출됩니다. 상한(300만 원) 초과 시 분할 구축 안내.
- **A4 제안서 인쇄** — 시뮬레이터 결과와 ROI 요약을 1페이지 A4 제안서(제안번호·제안일·대상·범위·견적·기대효과·포함/제외·진행 절차)로 조판해 `window.print()` 합니다. `@media print` + `@page A4`.
- **무료 진단 문의 폼** — 입력 내용으로 `mailto:` 문구와 복사용 문의 텍스트를 생성합니다. (자동 발송 없음)
- **파비콘·배지**: 시안 4 엘루 아이콘(`assets/elloo_icon_b64.txt`, WebP data URI) 36×36. **히어로 카드·OG 커버**: 전신 엘루(`assets/elloo_fullbody_clean.png`).

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 완성된 단일 HTML (빌드 산출물, 외부 요청 0) |
| `og-cover.png` | 1200×630 공유 카드 (전신 엘루 + 헤드라인) |
| `src/index.template.html` | 템플릿 (`__ICON__`·`__FULLBODY__` 자리표시자) |
| `build.py` | 템플릿 + 에셋 → `index.html`·`og-cover.png` 빌드 |
| `tests/qa.py` | Playwright 로컬 QA 61항목 (ROI·견적 수식·A4 PDF·문의 폼·반응형 무오버플로) |
| `tests/out/` | QA 리포트·스크린샷·A4 제안서 PDF 증빙 |

## 빌드·검증

```bash
python3 build.py
LD_LIBRARY_PATH=/workspace/.pwlibs:/workspace/.local/chromedeps python3 tests/qa.py
```

## 운영

- 운영: AutoFlow 운영팀 · 엘트립(주) · 사업자등록번호 844-88-02027
- 문의: ellootools@gmail.com
- 표기 금액은 시뮬레이터 예시이며 무료 진단 후 서면 고정 견적으로 확정합니다.
