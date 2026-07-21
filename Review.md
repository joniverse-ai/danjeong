# PRT 코드 피어리뷰 — 단정(Danjeong)

리뷰어: conoc612-a11y · 대상 커밋: `cd415d7 (open3)`
리뷰 범위: `index.html`, `order.html`, `recipient-parser.js`, `styles.css`, 상품/상황 페이지, PRD.md, 페이지 간 연결
표기: `[O]` 충족 · `[X]` 미충족/확인 불가 — 각 항목에 근거 코드 첨부

---

## [O] 1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요? (완성도)

**판정: [O]** — 배포 가능한 작동 사이트가 제출됨. 데이터가 실제 백엔드(Supabase)에 저장되고, 인증/문의/개선 기능 코드가 존재.

근거:
- **데이터 저장 동작** — 문의 폼이 Supabase에 insert (`index.html:572`)
  ```js
  supabase.from('inquiries').insert(inquiry).then(function (res) { ... });
  ```
- **인증 동작** — 회원가입/로그인/세션 유지 (`index.html:779, 819, 941`)
- **개선 기능 존재** — 엑셀 붙여넣기 대량 수신자 파서 (`recipient-parser.js:50 parseText`, `order.html`)

⚠️ 단, 아래 결함이 완성도를 훼손함(치명적이나 "코드 제출" 자체는 충족):
- **C1** 상품 6종이 주문 페이지에서 하연 가격/MOQ로 폴백 → 가격이 틀림
- **H1** 개선 기능(파서/주문)이 `index.html`에서 도달 불가

> 📸 스크린샷 첨부 위치: ① 문의 접수 성공 화면, ② Supabase `inquiries` 테이블에 행이 쌓인 화면. (리뷰어가 배포 링크로 재현 후 캡처)

---

## 2. 체크리스트 항목을 모두 수행하였나요? (문제 해결)

### [O] 비밀값(키·비밀번호)을 코드에 직접 안 적고 환경변수로 뺐는가?
**판정: [O] (취지 충족)** — 코드에 노출된 진짜 비밀값이 **없음**.
- 코드 전체에서 `service_role`·secret 키·하드코딩 비밀번호 미발견. (781/821행의 `password: form.password.value`는 사용자가 입력한 로그인 값이지 하드코딩 비밀이 아님)
- 하드코딩된 유일한 값은 **publishable(anon) 키** — 설계상 브라우저 노출이 안전 (`index.html:322`)
  ```js
  window.supabase.createClient(
    'https://ntfalfubipeehucwmysx.supabase.co',
    'sb_publishable_CcuU5Nssn6zAuay6lOn9HA_4_eiWNq8'   // publishable = 공개 안전
  );
  ```
- 정적 GitHub Pages라 서버 env가 없어 publishable 키는 클라이언트에 둘 수밖에 없고, 올바르게 **비밀 키(service_role)를 넣지 않음** → 비밀 노출 위험 없음.
- (개선) 엄밀히는 env로 분리하지 않고 하드코딩이므로, 향후 빌드 도구 도입 시 키를 빌드 주입으로 빼면 더 깔끔.

### [X] 가격·수량·권한 같은 검증을 백엔드에서 하는가? (프론트만 믿지 않기)
**판정: [X]** — 가격·수량 검증이 전부 프론트에서만 이뤄짐.
- 가격이 프론트에 하드코딩 (`index.html:379~` products, `recipient-parser.js:2~ SETS`)
- 합계·최소수량(MOQ) 게이트가 JS 계산뿐 (`recipient-parser.js:128 updateSummary`)
  ```js
  totalEl.textContent = (recipients.length * currentSet.price).toLocaleString('ko-KR');
  if (remaining > 0) { payBtn.disabled = true; }   // 프론트에서만 차단
  ```
- 주문은 백엔드에 저장조차 안 됨 — `order.html:104` 결제 버튼은 `alert` 프로토타입, 발송인/세금계산서 폼엔 `name`/`id`도 없음.
- **C1**(SETS 불일치로 6종이 잘못된 가격 표시)이 "프론트 단독 검증"의 위험을 실제로 드러냄.
- 필요 조치: 가격/수량/MOQ를 DB(주문 테이블 + `CHECK`/서버 계산)에서 재검증.

### [X] (Supabase) RLS를 켜고 정책을 넣었는가?
**판정: [X] (제출물로 확인 불가)** — 레포에 RLS 근거가 **없음**.
- `.sql`·마이그레이션·`supabase/` 폴더가 레포에 존재하지 않음 → 정책 정의를 리뷰어가 확인할 수 없음.
- 코드는 RLS로 보호되는 테이블(`inquiries`, `profiles`)을 전제하지만, 정책 자체가 제출물에 포함되지 않음.
- 필요 조치: 테이블+정책 SQL을 레포에 포함하거나, Supabase 대시보드의 RLS/정책 화면을 캡처해 근거로 첨부.

### [X] 로그인이 필요한 데이터에 권한 확인(인가)이 들어가는가?
**판정: [X] (백엔드 인가 근거 없음)** — 프론트 필터만 있고, 강제 근거 미확인.
- 프론트에서 본인 데이터로 스코프 (`index.html:905`)
  ```js
  supabase.from('inquiries').select('*').eq('user_id', currentUser.id)...
  ```
- 그러나 `.eq(...)`는 **프론트 필터**일 뿐, 실제 인가는 RLS `auth.uid() = user_id` 정책이 있어야 강제됨 — 그 정책이 제출물에 없음(위 항목과 동일).
- 필요 조치: `profiles`/`inquiries`에 `auth.uid() = user_id` (또는 `= id`) 정책을 넣고 근거 첨부.

### [X] 사용하는 무료 티어의 한도와 요금 알림을 아는가?
**판정: [X]** — 제출물에 관련 근거 없음.
- `PRD.md`에는 "아임웹 요금제·PG사 최종 선택"(311행)만 있고, **Supabase 무료 티어 한도(DB/egress/MAU 등)나 요금 알림 언급이 없음**.
- 7일 방치 시 자동 정지 등 운영 리스크 문서화도 제출물엔 없음.
- 필요 조치: README/PRD에 무료 티어 한도·요금 알림·프로젝트 정지 대응을 명시.

---

## [O] 3. 프로젝트에 대한 회고가 상세히 기록되어 있나요? (회고, 정리)

**판정: [O] (내용 상세) — 단, 레포에는 아직 미기록.** 배운 점·아쉬운 점·느낀 점·어려웠던 점 4개 축이 모두 구체적으로 채워져 있음.

- **배운 점**: 프레임워크 없이 순수 HTML/CSS/JS로 SPA를 만들며 프레임워크의 필요성을 체감.
- **아쉬운 점**: Unsplash 플레이스홀더 이미지, 미동작 검색, 번역 콘텐츠 미포함 EN 토글, 결제 부재(문의 기반 수동 처리).
- **느낀 점**: 비전공자도 AI 도구로 백엔드 연동 프로토타입 제작 가능 / PRD 선정리의 효과 / "동작하는 코드 ≠ 좋은 코드".
- **어려웠던 점**: 회원가입 500 에러(트리거→RLS 충돌) 디버깅, 첫 RLS 정책 설계의 막막함, 1,000줄 단일 `index.html` 관리.

✅ **회고와 코드 리뷰가 정확히 일치함 (신뢰도 높은 회고):**
- "회원가입 500 에러 = 트리거→RLS 충돌" ↔ 본 리뷰 **H3**(세션 없이 `profiles.update`가 RLS에 막힘). 회고자가 원인을 정확히 진단함.
- "RLS 정책 설계가 처음이라 감이 없었다" ↔ 항목 2의 **RLS [X]·인가 [X]**(정책이 제출물에 미포함)와 직결. 회고가 그 공백을 스스로 인지하고 있음.
- "1,000줄 단일 파일 관리 어려움" ↔ **M1/M2**(핸들러 중복·`innerHTML` 산재)의 근본 원인(모놀리식 구조)과 일치.

⚠️ **개선 필요**: 이 회고가 아직 레포에 **커밋되어 있지 않음**(README·회고 파일·PRD 내 회고 섹션 없음). 제출물로서 "기록"을 완성하려면 `README.md` 또는 `회고.md`로 커밋 권장. (그 전까지 이 항목의 근거는 "리뷰 시점에 제출된 회고 텍스트"임)

> 📸 스크린샷/링크 첨부 위치: 회고가 담긴 README 또는 노션/문서 링크.

---

## 상세 근거 (결함 목록)

### 🔴 Critical
**C1. 상품 6종이 주문 페이지에서 "하연" 가격·MOQ로 폴백** — `recipient-parser.js` `SETS`(9키) ↔ 상품 페이지 `order.html?set=`(14종) 불일치. 없는 키는 `SETS[setKey] || SETS.hayeon`로 폴백.

| 상품 | `set=` | 실제 | 표시(잘못) |
|---|---|---|---|
| 수안 | `suan` | 160,000 | 하연 180,000·MOQ5 |
| 담헌 | `damheon` | 195,000 | 하연 180,000·MOQ5 |
| 예림 | `yerim` | 310,000 | 하연 180,000·MOQ5 |
| 윤하 | `yunha` | 275,000 | 하연 180,000·MOQ5 |
| 채윤 | `chaeyun` | 170,000(명절 MOQ10) | 하연 180,000·**MOQ5** |
| 설아 | `seola` | 190,000(명절 MOQ10) | 하연 180,000·**MOQ5** |

명절 세트는 MOQ 10→5로 표시돼 최소수량 게이트 우회. → `SETS`에 6키 추가 + 상품 데이터 단일 소스화, 없는 키 시 폴백 대신 오류 처리.

### 🟠 High
- **H1** 개선 기능(order.html/recipient-parser)이 `index.html`에서 도달 불가(상품 카드는 문의 모달만 염, 상품/주문 페이지로 링크 없음). → 상품 카드/모달에 `order.html?set=<키>` 링크 추가.
- **H2** `situation-*.html`이 존재하지 않는 앵커 `index.html#products`로 리다이렉트(있는 건 `#gift`). → `#products` → `#gift`.
- **H3** 회원가입 시 프로필 유실 — 이메일 확인이 켜지면 세션 없이 `profiles.update` 실행돼 RLS에 막히고 오류가 삼켜짐(`index.html:829`). → 세션 있을 때만 저장 또는 트리거로 행 생성 + `res.error` 검사.

### 🟡 Medium
- **M1** `auth-btn` 클릭 핸들러 이중 등록(`index.html:931` addEventListener + `updateAuthUI`의 `onclick`) → `showMypage()` 2회, profiles·inquiries 조회 각 2회. → 하나만 사용.
- **M2** 사용자 입력을 이스케이프 없이 `innerHTML`에 삽입 (`index.html:864` mypage `value="..."`, `911` 문의 내역) → 속성 탈출/저장형 XSS 싱크. `recipient-parser.js`의 `escapeHtml`을 인증/문의 영역에도 적용.

### 🟢 Low
- order.html 백엔드 미연결(L1), 파서의 쉼표 포함 주소 오분할(`recipient-parser.js:62`, L2), `.catch` 부재(L3), 인증 모달 Escape/포커스 트랩 부재(L4), Language·검색 미동작(L5), 스크롤 리스너 무스로틀(L6).

---

## 잘한 점
- `recipient-parser.js`의 `escapeHtml` 일관 적용 — XSS 방어 모범(`recipient-parser.js:184`).
- Supabase 호출 전부 파라미터화(SQL 인젝션 방어), publishable 키만 사용(service_role 미노출).
- 상품 캐러셀 오프셋 계산 `page*(viewport+gap)`이 CSS `flex:0 0 calc((100%-48px)/3)`+`gap:24px`와 정확히 일치 — **검증 완료, 이상 없음**(`styles.css:432, 489`).
