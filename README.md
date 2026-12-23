# 2027 원천징수 2.2% 계산기

프리랜서·인적용역 사업소득 원천징수 세율 인하(3.3% → 2.2%)를 즉시 계산하는 단일 정적 웹페이지입니다.

- **라이브 URL**: https://puengcurry05.github.io/withholding-22-calc/
  - 저장소: [`puengcurry05/withholding-22-calc`](https://github.com/puengcurry05/withholding-22-calc) (공개 · `main` 브랜치 루트 · GitHub Pages)
- 법령 확인일: 2026-12-22

## 기능

- **세전 → 실수령액**: 지급액을 넣으면 소득세·개인지방소득세·실수령액을 계산하고, 2026년 3.3% 대비 실수령액 차액을 비교
- **실수령액 → 세전 역산**: 받고 싶은 실수령액 이상이 되는 가장 작은 세전 지급액 계산
- **지급일 기준 선택**: 2026. 12. 31.까지 지급(3.3%) vs 2027. 1. 1. 이후 지급(2.2%)
- **3.3% 유지 업종 선택**: 의료보건 용역, 보험모집인, 방문판매·후원방문판매원, 음료품 계약배달 판매원, 외국인 직업운동가(22%)
- **10원 미만 절사 반영**: 소득세 10원 미만 절사 → 절사된 소득세의 10%인 개인지방소득세도 10원 미만 절사
- **결과 복사**, URL 쿼리로 조건 공유(`?amount=3000000&date=after&type=general&mode=gross`)

## 근거 법령

- 소득세법 일부개정법률(법률 제22151호, 2026. 12. 22. 공포, 2027. 1. 1. 시행) 제129조 제1항 제3호, 부칙 제16조
  - 2027. 1. 1. 이후 원천징수의무자가 소득을 지급하는 경우부터 소득세 2% 적용
  - 의료보건 용역(대통령령), 보험모집인, 방문판매·후원방문판매원, 음료품 계약배달 판매원은 3% 유지
  - 외국인 직업운동가는 20% 유지
- 지방세법 제103조의13 제1항: 원천징수하는 소득세의 10%를 개인지방소득세로 특별징수
- 국고금관리법 제47조 제1항: 10원 미만 끝수 계산하지 않음
- 소득세법 제86조, 시행령 제149조의3: 소액부징수(1천원 미만) 및 계속·반복 인적용역 예외

## 기술 구성

- 단일 `index.html` (인라인 CSS·JS, 외부 요청 없음), `favicon.svg`, `og-image.png`, `robots.txt`, `sitemap.xml`
- `WebApplication` + `FAQPage` JSON-LD, Open Graph/Twitter 카드, canonical
- 100% 클라이언트 계산 — 입력값은 어디에도 전송·저장되지 않음

## AdSense 코드 넣는 위치

`index.html`에 `[AdSense]` 주석 두 곳(계산기 상단, 본문 하단)을 준비해 두었습니다. 사이트 심사 승인 후 해당 주석을 해제하고 `ca-pub-...` / `data-ad-slot` 값을 채우면 됩니다.

## 함께 보는 도구·글

- **2027 알바 고용보험 가입 판정기** (같은 도구 모음): https://puengcurry05.github.io/aiworknote-tools/employment-insurance-2027/
- **도구 모음 허브**: https://puengcurry05.github.io/aiworknote-tools/
- **상세 정리 글**: https://aiworknotekr.tistory.com/entry/withholding-22-calc-2027
- **유튜브 30초 쇼츠**: https://www.youtube.com/shorts/SGzV5dN3ji0 · 채널 https://www.youtube.com/@aiworknotekr

## 면책

참고용 계산 도구이며 세무 자문이 아닙니다. 의료보건 용역의 범위 등은 개정 시행령에서 확정되므로 시행령 공포 후 재확인이 필요합니다.
