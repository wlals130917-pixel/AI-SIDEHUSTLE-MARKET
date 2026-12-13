# AI 부업 마켓 (AI Side Hustle Market)

AI로 부업을 시작하려는 사람을 위한 **디지털 상품 스토어**입니다. 파일 하나(`index.html`)로 동작하는 정적 페이지이며, 서버나 설치 없이 브라우저에서 바로 열립니다. **14종 전부 래피드(Latpeed)에서 실제로 판매 중**이고, 카드의 구매 버튼이 실제 판매 페이지로 연결됩니다.

## 미리보기

```
https://wlals130917-pixel.github.io/AI-SIDEHUSTLE-MARKET/
```

## 무엇이 들어 있나

- **마켓 탭** — AI 부업 디지털 상품 **14종** 카드 목록(전부 `실제 판매 중` 배지), 카테고리 칩(프롬프트 팩 4 · AI 쇼츠·영상 3 · 블로그·글쓰기 4 · 노션·자동화 3), 상품 상세 보기, 장바구니
- **내 마켓(셀러) 탭** — 누적 매출·판매 건수 지표, 월 예상 수익 시뮬레이터, 체험 상품 등록과 주문 내역
- **래피드 구매 버튼** — 상세 화면마다 「래피드에서 구매하기 · 가격」 버튼이 해당 상품의 실제 판매 페이지로 이동
- **장바구니 → 체험 결제 → 주문 완료** 흐름과 파일 미리보기 모달(화면 체험용)
- 다크 모드 자동 대응, 모바일 우선 레이아웃, 키보드 접근성(포커스 링·aria 속성)

장바구니·주문 기록은 브라우저 `localStorage`에만 저장되므로 새로고침해도 유지됩니다.

## 상품 라인업 (14종 · 900원~3,500원)

| # | 상품 | 가격 | 래피드 판매 페이지 |
| --- | --- | --- | --- |
| 01 | 챗GPT·클로드 돈 버는 프롬프트 100선 | 2,500원 | https://www.latpeed.com/products/lfRIS |
| 02 | AI 쇼츠·릴스 10분 제작 올인원 킷 | 2,900원 | https://www.latpeed.com/products/GJT17 |
| 03 | 네이버 블로그 AI 수익화 가이드북 | 2,500원 | https://www.latpeed.com/products/cK7Pg |
| 04 | AI 부업 수익·시간 트래커 노션 템플릿 | 1,500원 | https://www.latpeed.com/products/dheUQ |
| 05 | AI 배경화면·굿즈 이미지 프롬프트 50선 | 900원 | https://www.latpeed.com/products/u4XhI |
| 06 | 왕초보 AI 전자책 출간 7일 로드맵 PDF | 3,500원 | https://www.latpeed.com/products/NxSG_ |
| 07 | 3D·애니 스타일 AI 숏폼 스토리보드 팩 | 2,500원 | https://www.latpeed.com/products/u_Ld_ |
| 08 | 무료 AI 툴만으로 숏츠 편집·자막 끝내기 | 1,900원 | https://www.latpeed.com/products/d1ElG |
| 09 | 터지는 썸네일·후킹 카피 프롬프트 60선 | 1,500원 | https://www.latpeed.com/products/-Qdye |
| 10 | 상세페이지·스토어 카피라이팅 프롬프트 40선 | 2,200원 | https://www.latpeed.com/products/MIYpv |
| 11 | 조회수 터지는 이슈·재테크 글쓰기 AI 템플릿 | 1,900원 | https://www.latpeed.com/products/1M3H4 |
| 12 | 미니 전자책·PDF 1시간 완성 프롬프트 | 2,900원 | https://www.latpeed.com/products/E9GIK |
| 13 | 1인 AI 크리에이터 콘텐츠 캘린더 노션 템플릿 | 1,900원 | https://www.latpeed.com/products/9HKel |
| 14 | AI 부업 정산·플랫폼 수수료 계산기 시트 | 1,200원 | https://www.latpeed.com/products/tLh3u |

전체 스토어: https://www.latpeed.com/spaces/0

## 실제 구매와 데모 결제

- **실제 구매** — 각 상품 상세의 「래피드에서 구매하기 · 가격」 버튼을 누르면 래피드 판매 페이지로 이동하고, 결제 후 바로 파일을 받습니다.
- **데모 결제** — 장바구니와 체험 결제 화면은 사용감을 보여 주기 위한 시뮬레이션이라 실제 돈이 오가지 않습니다. 매출·주문 수치도 예시입니다.

## 실행 방법

`index.html`을 브라우저로 열면 끝입니다. 로컬 서버로 보고 싶다면:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 스타일·마크업·스크립트가 모두 포함된 단일 페이지 (외부 의존성 없음) |
| `README.md` | 이 문서 |

## 라이선스

개인 용도로 자유롭게 사용하세요. 폰트는 시스템 폰트(Pretendard, Apple SD Gothic Neo, Malgun Gothic) 폴백을 사용합니다.
