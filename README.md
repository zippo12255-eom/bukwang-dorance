# 부광도란스 공식 소개 페이지

대구광역시 북구 유통단지로 38, 라동 114호(산격동, 전기재료관)에 있는 전기·전력 변환장치 전문 업체 **부광도란스(BUKWANG DORANCE)** 의 공식 홈페이지입니다.

- 취급 품목: 단상·삼상 다운 트랜스(1.5kVA 3상 단권형 3상 380V→220V, 10kVA·100kVA, 함체형 복권형·오픈형, 단권형 건식 10kVA 380V→220V), 판넬형 조작용 트랜스, 트랜스퍼 스위치 시스템·배전반 자재, 피앤케이하이테크 다르다(DARDA) 순수정현파 인버터·인산철 배터리 충전기 **공식 대리점**
- 연혁: **1980년 창업(선대) · 2015년 현 대표(엄성은) 승계 개업**
- 문의: 053-604-4300 · zippo1225@naver.com
- 스마트스토어: https://smartstore.naver.com/zippo1225

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 소개 페이지 (제품·기업 정보·FAQ, 구조화 데이터 포함) — 5개 카테고리 내비게이션 |
| `transformers.html` | 변압기 · 다운/승압 트랜스 (판넬형 25W~1kVA, 3상 단권형 1.5kVA 3상 380V→220V 195×140×170mm 정면·명판·측면, 함체형 복권형 10kVA·100kVA 380V→220V, 단권형 건식 10kVA 380V→220V 전면·후면, 오픈형, 유입식 150kVA·500kVA, 사양표, 실제 사진) |
| `inverter.html` | 다르다(DARDA) 순수정현파 인버터 (DK 시리즈 12V·24V, 1,000W~10,000W 모델표, 제품 사진 5장, 용량 가이드) |
| `chargers.html` | 다르다(DARDA) 인산철 배터리 충전기 (PDC 시리즈 12V 10~100A · 24V 8~60A, 제품 사진 3장, 구성도) |
| `switch.html` | 트랜스퍼 스위치 · 배전반 자재 (자동 ATS·수동 MTS, 배선용 차단기, 절체 구성도) |
| `prod-*.jpg`, `darda-inverter.png` | 제품 사진 |
| `robots.txt`, `sitemap.xml`, `llms.txt` | 검색·AI 검색용 안내 (sitemap 5개 URL, llms.txt 4개 하위 페이지 링크) |
| `.nojekyll` | GitHub Pages의 Jekyll 처리 생략 |

하위 페이지 4종은 워크스페이스의 `bukwang-dorance-pages.py` 가 `index.html` 의 `<style>` 을 그대로 읽어 생성합니다. 디자인(색 변수·다크모드·타이포·`product-thumb` 4:5 프레임)은 모든 페이지가 동일합니다.

## 배포

`main` 과 `gh-pages` 두 브랜치에 같은 내용을 푸시합니다. GitHub Pages는 `gh-pages` 브랜치를 바라봅니다.

```
git push origin main
git push origin main:gh-pages
```

GitHub Pages 주소: https://zippo12255-eom.github.io/bukwang-dorance/
