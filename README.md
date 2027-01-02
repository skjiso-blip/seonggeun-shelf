# seonggeun-shelf — 성근의 선반 (완전판 PWA)

https://skjiso-blip.github.io/seonggeun-shelf/

iPhone Safari에서 열고 **공유 → 홈 화면에 추가**하면 홈 화면 아이콘(앱처럼 전체 화면)으로 쓸 수 있습니다.

## 들어 있는 것
- **132장** (LP 88 · CD 38 · Wish 6) — 스프라이트 커버 3장(`covers_sheet_0/1/2.jpg`)
- **1탭 직링크 128장** (KR Apple Music 123 · YouTube 5) — 링크 없음 4장은 회색 검색 아이콘
- **평론** `reviews.js` (132/132장) · **Gear** `gear.js` (132/132장, 공식 기록만)
- 검색(한↔영 별칭) · 장르/포맷/초반 필터 · 정렬(최근등록순 ↑ 기본) · 랜덤 1장
- 앤틱 월넛 **커버월** · **DNA 통계** 탭
- 쿠퍼티노 스타일 (라이트 `#F2F2F7` / 다크 모드 자동), 44px 이상 버튼
- PWA: `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192/512.png`, `sw.js`(오프라인 캐시)

## 개인 기록 (암호화)
- 가격·구매처·주문번호·메모는 평문으로 저장하지 않습니다.
- `private.enc.json` — **AES-256-GCM**, 키는 **PBKDF2-SHA256(310,000회)** 로 비밀번호에서 파생.
- 화면 상단 **🔒 개인 기록 잠금 해제** → 비밀번호 입력 시 브라우저 안에서만 복호화되어 상세 시트에 표시.
- ‘이 기기에서 잠금 유지’(기본 체크) 시 이 기기의 `localStorage`에 파생 키만 저장되며, **개인 기록 잠그기**를 누르면 즉시 삭제됩니다.

## 공개 원칙
- 공개 데이터: 앨범명·아티스트·연도·판본/에디션·포맷·보유 상태·커버·Apple Music/YouTube 링크·평론·공식 Gear·공개 DNA 통계.
- 비공개: 가격·구매처·주문번호·개인 메모·판매처 링크 (모두 `private.enc.json` 안에만).
