# Code Review — 단정(Danjeong)

리뷰어: conoc612-a11y · 대상 커밋: `cd415d7 (open3)`
리뷰 범위: `index.html`, `order.html`, `recipient-parser.js`, `styles.css`, 상품/상황 페이지, 페이지 간 연결

---

## 종합 평가
디자인 완성도와 콘텐츠는 높고, `recipient-parser.js`의 XSS 방어(`escapeHtml`)와 Supabase 호출 파라미터화 등 기본기가 좋다. 다만 **여러 파일에 걸친 연결에서 치명적 결함**이 있다: (1) 상품 6종이 주문 페이지에서 엉뚱한 가격/최소수량으로 표시되고, (2) 핵심 개선 기능(대량 주문 파서)이 홈에서 아예 도달 불가하며, (3) 회원가입 프로필이 유실된다.

---

## 🔴 Critical

### C1. 상품 6종이 주문 페이지에서 "하연" 가격·MOQ로 잘못 표시됨 — `recipient-parser.js` `SETS` ↔ 상품 페이지 `set=` 불일치
`recipient-parser.js`의 `SETS`에는 9개 키(hayeon, goyo, gaon, sodam, onyul, jeongyeon, hanah, seori, moyeon)만 있는데, 상품 페이지들은 아래 키로 `order.html?set=`을 호출한다. 없는 키는 `SETS[setKey] || SETS.hayeon`로 **하연에 폴백**된다.

| 상품 | `set=` | 실제 가격 | 주문 페이지 표시(잘못) |
|---|---|---|---|
| 수안 | `suan` | 160,000 | 하연 180,000 · MOQ 5 |
| 담헌 | `damheon` | 195,000 | 하연 180,000 · MOQ 5 |
| 예림 | `yerim` | 310,000 | 하연 180,000 · MOQ 5 |
| 윤하 | `yunha` | 275,000 | 하연 180,000 · MOQ 5 |
| 채윤 | `chaeyun` | 170,000 (명절, MOQ 10) | 하연 180,000 · **MOQ 5** |
| 설아 | `seola` | 190,000 (명절, MOQ 10) | 하연 180,000 · **MOQ 5** |

- **영향**: 잘못된 단가·상품명으로 주문 요약이 계산됨(가격 무결성 붕괴). 명절 세트(채윤·설아)는 MOQ 10이어야 하는데 MOQ 5로 표시돼 **최소 주문 수량 게이트가 우회**됨.
- **수정**: `SETS`에 누락된 6개 키(그리고 index의 상품 데이터와 동일한 가격/MOQ) 추가. 근본적으로는 상품 데이터를 한 곳(단일 소스)에 정의하고 index/파서가 공유하도록. 없는 키일 때 조용히 폴백하지 말고 오류/안내 처리.

---

## 🟠 High

### H1. 개선 기능(대량 주문 파서)이 홈에서 도달 불가 — orphaned pages
`index.html`은 `product-*.html`, `order.html`, `situation-*.html` 중 **어느 것에도 링크가 없다**(상품 카드는 문의 모달만 염). 즉 `order.html` + `recipient-parser.js`(이 프로젝트의 가장 공들인 개선 기능)에 사용자가 정상 경로로 진입할 수 없다.
- **수정**: 상품 모달/카드에 "주문하기 → `order.html?set=<키>`" 링크 추가, 또는 상품 카드가 `product-*.html`로 이동하도록 연결.

### H2. `situation-*.html` 리다이렉트 앵커가 존재하지 않음
`situation-contract.html` 등은 `index.html#products`로 meta-refresh 하지만, `index.html`에 `id="products"` 요소가 없다(선물 섹션 id는 `gift`).
- **수정**: `#products` → `#gift`.

### H3. 회원가입 시 회사명/이름/연락처가 소리 없이 유실됨 — `index.html` `showSignup()`
이메일 확인이 켜져 있으면 `signUp` 직후 세션이 없음(`res.data.session === null`). 그 상태에서 `profiles.update(...)`가 anon 권한으로 실행돼 RLS(`auth.uid()=id`)에 막혀 0건 처리되는데, `.then`이 결과를 검사하지 않아 실패가 삼켜진다. 입력한 프로필이 사라짐.
- **수정**: 세션이 있을 때만 프로필 저장, 또는 DB 트리거로 `profiles` 행 생성 후 최초 로그인 시 저장. update의 `res.error` 검사.

---

## 🟡 Medium

### M1. `auth-btn` 클릭 핸들러 이중 등록 → 마이페이지 조회 2회 — `index.html`
하단 `authBtn.addEventListener('click', ...)`와 `updateAuthUI()`가 설정하는 `authBtn.onclick`이 둘 다 실행됨. 로그인 상태에서 버튼 클릭 시 `showMypage()`가 2번 돌아 profiles·inquiries 조회가 각 2회 발생.
- **수정**: 하나만 사용(권장: `addEventListener` 블록 제거, `updateAuthUI`의 `onclick`만 유지).

### M2. 사용자 입력을 이스케이프 없이 `innerHTML`에 삽입 — `index.html` `showMypage()` / 문의 내역
```js
'<input ... value="' + (p.company || '') + '" ...>'   // p.name, p.phone, currentUser.email
'<span class="inquiry-product">' + q.product_name + '</span>'
```
`value="..."`에 `"><img src=x onerror=...>` 삽입 시 속성 탈출로 실행. 현재는 본인만 읽어 self-XSS로 제한적이나, `inquiries`는 익명 insert가 가능하므로 관리자 화면에서 `innerHTML` 렌더 시 저장형 XSS로 확대됨.
- **참고**: `recipient-parser.js`는 `escapeHtml`을 일관 적용해 이 문제가 없다. **같은 방식을 인증/문의 영역에도 적용**하면 됨.

---

## 🟢 Low / 개선 제안
- **L1. `order.html` 백엔드 미연결**: 발송인/세금계산서 폼 입력에 `name`/`id`가 없고 제출 핸들러도 없음. `recipients` 배열은 메모리에만 존재하고 "결제하기"는 `alert` 프로토타입 — 주문 데이터가 어디에도 저장되지 않음(백엔드 저장은 문의 폼→`inquiries`에서만 발생).
- **L2. `recipient-parser.js` 파싱 한계**: 탭·따옴표가 없는 줄은 `line.split(/,/)`이라 **주소에 쉼표가 있으면**(예: "서울시 강남구, …") 필드가 밀림. 중복 감지는 공백 제거+대소문자 구분만 함.
- **L3. 프로미스 예외 미처리**: `signUp→profiles.update`, `getSession()` 등에 `.catch` 없음.
- **L4. 접근성**: `Escape` 닫기가 상품 모달에만 있음(인증 모달 없음). 모달에 `role="dialog"`/`aria-modal`/포커스 트랩 부재.
- **L5. 미동작 UI**: Language(KR/EN) 전환·헤더 검색창이 실기능 없음.
- **L6. 스크롤 리스너 2개 무스로틀**: `requestAnimationFrame`으로 묶기 권장.

---

## 백엔드에서 확인 필요 (프론트로 검증 불가)
- `inquiries` SELECT 정책이 `auth.uid() = user_id`인지 (아니면 타인 문의 조회 가능).
- `profiles` 행 생성 트리거/정책 존재 여부(H3 직결).
- 제출 직전 무료 프로젝트 resume 확인(7일 방치 자동 정지).

---

## 잘한 점
- `recipient-parser.js`의 `escapeHtml` 일관 적용 — XSS 방어 모범 사례.
- Supabase 호출 전부 파라미터화(SQL 인젝션 방어), publishable 키 사용(service_role 미노출).
- 상품 캐러셀 오프셋 계산(`page*(viewport+gap)`)이 CSS `flex: 0 0 calc((100%-48px)/3)` + `gap:24px`와 정확히 일치함 — **검증 완료, 이상 없음**.
- 문의 insert의 `res.error` 처리, RLS 기반 설계, 콘텐츠/모듈 구성 깔끔.
