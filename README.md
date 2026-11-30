# 희동이 비서실

개인용 대시보드입니다. 개인 데이터는 **암호화된 `vault.json` 하나**에만 들어 있고, 페이지를 열 때
비밀번호로 이 브라우저 안에서만 풀립니다. (검색 노출 비공개)

## 구조

- `index.html` — 잠금 화면 + 대시보드 껍데기 (CSS·렌더러만 있고 데이터는 없음)
  - 복호화: Web Crypto `crypto.subtle` — PBKDF2-SHA256 200,000회 → AES-256-GCM
- `vault.json` — 암호문만: `{"v":1,"iter":200000,"salt":"…","iv":"…","ct":"…"}`
  - 히어로 그림 · ⏰ 오늘 마감 · 오늘의 브리핑 · 오늘의 타로 · 할 일 18개 · 다가오는 기한 · 📚 자료실 12장
- `manifest.json`, `icon-*.png`, `apple-touch-icon.png` — 홈 화면에 추가할 때 쓰는 앱 아이콘

## 매일 아침 갱신

`.build/` 는 git에 올라가지 않는 로컬 작업 폴더입니다. (비밀번호는 `.build/.pass`, 권한 600)

1. `.build/source_data.json` — 브리핑(`briefing`) · 타로(`tarot`) · 오늘 마감(`today_due`) · 할 일(`items`) · 기한(`timeline`)
2. `.build/source_library.html` — 📚 자료실 카드 블록
3. `python3 /workspace/heedong-office/.build/encrypt_build.py` → `vault.json` 새로 암호화 (salt·iv 매번 새로)
4. `git add -A && git commit -m "오늘의 브리핑" && git push`

`index.html` 은 고칠 필요 없습니다. 껍데기(디자인·기능)를 바꿀 때만 `.build/template.html` 수정 후
`python3 /workspace/heedong-office/.build/build_index.py`.

체크 상태와 메모는 각 기기 브라우저(localStorage)에만 저장되고 서버로 보내지 않습니다.
"이 기기에서 기억하기"를 켜 두면 이번에 푼 열쇠(파생 키)만 그 브라우저에 남고,
헤더의 🔒 잠금을 누르면 바로 지워집니다.
