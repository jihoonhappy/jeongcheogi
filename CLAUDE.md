# 정보처리기사 필기 트레이너 — 저장소 안내

이 저장소는 정보처리기사 필기를 준비하는 학습 웹앱입니다. GitHub Pages 로 배포되는 **정적 사이트**이며
서버도 빌드 단계도 없습니다. 파일을 고쳐 커밋하면 그대로 배포됩니다.

- 사이트 https://jihoonhappy.github.io/jeongcheogi/
- 저장소 https://github.com/jihoonhappy/jeongcheogi

---

## 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 개념 학습 앱 — SRS(5단계 박스), 확신도 구분, 통계, 듣기 모드, MP3 플레이어. 자체 제작 636문항(출제 632) |
| `gichul.html` + `gichul.js` | 기출 트레이너 — 학습 모드 8가지, 모의고사. 2022-1 ~ 2026-1 기출 1,300문항(고유 843, 2027 범위 안 842) |
| `sync.html` + `sync.js` + `sync-codec.js` | 기기 간 학습기록 QR 동기화 |
| `lib/qrgen.min.js` | QR 생성 (qrcode-generator 2.0.4, MIT) |
| `lib/jsqr.min.js` | QR 판독 (jsQR 1.4.0, Apache-2.0) |
| `data/subject1~5.js` | 자체 문항 611개 (`addQ([...])`). 파일 구분은 **옛 5과목** 기준 |
| `data/subject2027.js` | 2027 기준 보강 25문항 (id 6001~) |
| `data/exam_map2027.js` | 기출 uid → 2027 과목 번호(0 = 범위 밖) |
| `_kmap.md` | 출제기준 코드(k) 표와 옛 코드 대응표 |
| `data/exam*.js` | 회차별 기출 100문항 × 13 (`addExam(sid, [...])`) |
| `data/exam_expl.js` | 기출 해설 843개 (uid 기준) |
| `sw.js` | 오프라인 캐시 서비스 워커 |
| `tools/make_audio.py` | 듣기용 MP3 생성기 (edge-tts) |
| `tools/upload_audio_release.sh` | 음성을 GitHub Releases 로 올리는 스크립트 |
| `docs/` | 작업 기록 11건 — 설계 근거·감사 결과·검증 내역. 목차는 `docs/README.md` |

`audio/` 의 60트랙(약 186MB)은 **저장소에 올라가 있고 원격 `main` 에도 있습니다**(`a7d8817`).
GitHub Pages 가 그대로 서빙하며, `index.html` 의 기본 재생 경로(`apBase()`)가 `audio/` 입니다.
GitHub Releases(`audio-v1` 태그)는 **같은 트랙의 대체 경로**입니다. 트랙을 다시 만들면 **두 곳을 모두 갱신**해야 합니다.
`.gitignore` 대상은 `audio/샘플_*.mp3` 와 `audio_old/` 뿐입니다.
**`audio/`·`audio_old/` 를 지우지 마세요. 지우면 복구되지 않습니다.**

작업 배경이나 지난 결정의 근거가 필요하면 **`docs/README.md`** 에서 해당 문서를 찾아 읽으십시오.
특히 `sync-codec.js`(동기화 부호화·병합), 문항 품질 기준, 기출 PDF 파싱은 문서를 먼저 보지 않으면
같은 함정을 다시 밟습니다. 전체 상황은 `docs/정보처리기사-작업인계-2026-08-20.md` 하나에 정리돼 있습니다.

---

## 출제기준 — 2027 기준(4과목)

앱은 **2027.01.01~2029.12.31 출제기준**(필기 4과목 × 20문항 = 80문항, 2시간)을 따릅니다.
1 소프트웨어 개발 · 2 데이터베이스 구축 · 3 프로그래밍 언어 활용 · 4 정보시스템 구축관리.
재편 근거와 재분류 규칙은 `docs/정보처리기사-2027출제기준-재편-2026-11-16.md`.

**음성 트랙은 아직 옛 5과목 묶음입니다.** `tools/make_audio.py` 의 `SUBJ`·`load_bank()` 를 4과목·`subject2027`·`x:1` 제외로
고친 뒤 `--all` 로 전부 다시 만들기 전까지는 `--redo` 부분 재생성을 하지 마십시오(트랙 구성이 어긋납니다).

---

## 데이터 형식

### 자체 문항 (`data/subject1~5.js`)

```js
{id:1001, s:1, k:"1-1-2", t:"개발 모형", f:"A",
 q:"문제 지문", c:["보기1","보기2","보기3","보기4"], a:0, e:"해설"}
```

`id` **옛** 과목×1000+일련번호(보강분은 6001~) — 학습 기록 키라서 바꾸지 않습니다. `s` 와 천의 자리가 다를 수 있습니다 ·
`s` 2027 과목(1~4) · `k` 2027 출제기준 코드(53종, `_kmap.md`) · `t` 토픽 · `f` 출제빈도 A/B/C ·
`x:1` 2027 필기 범위 밖(데이터에만 남기고 출제하지 않음) · **`a` 정답 인덱스는 0-based**

### 기출 문항 (`data/exam2022_1.js` 등)

```js
addExam("2022-1",[{"n":1,"s":1,"ty":"잘못된 문장 찾기","q":"...","c":[...],"a":3,"u":123,"rep":2}]);
```

`n` 회차 내 번호 1~100 (`s = ⌈n/20⌉`, **옛 5과목 번호**. 앱은 `exam_map2027.js` 로 2027 과목으로 바꿔 씀) · `ty` 유형 5종 · `u` 고유 uid(해설은 `EXAM_EXPL[u]`) ·
`rep` 13회차 중 출제 횟수 · `fig:1` 그림이 있어야 풀리는 문항(현재 1종)

### 학습 기록 (localStorage)

```js
// jbg_trainer_v1 — 개념
{ v:1,
  stats:{ "<id>": {seen, right, wrong, box, due:'YYYY-MM-DD', last:'YYYY-MM-DD', lucky, unsure} },
  days:{ "YYYY-MM-DD": {solved, correct, solid, sec} },
  sessions:[ {date, mode, total, correct, solid} ],   // 최근 40
  pref:{ voice, rate, gap, audioBase, audioLast } }   // 기기 설정 — 동기화 대상 아님

// jbg-exam-v1 — 기출
{ hist:{ "<uid>": {n, w, lucky, unsure, last:'o'|'g'|'u'|'w', d:'YYYY-MM-DD'} },
  opt:{ shuffle, uniq, instant, count },
  runs:[ {t, label, n, ok, solid, g, u} ] }

// jbg-sync-pending — 받는 중인 QR 조각 (다 모이면 삭제됨)
```

정답률 표시는 모두 **확신 정답 기준**입니다. 찍어 맞힘·모름은 아는 문제로 치지 않습니다.

---

## 절대 규칙

1. **`sw.js` 의 `CACHE` 상수를 고칠 때마다 반드시 올린다.**
   올리지 않으면 사용자 기기에 옛 버전이 그대로 남습니다.

2. **정답(`a`)은 반드시 실제로 검증한다.** 코드 문항은 실행해 보고, 절차 문항은 출처를 확인합니다.

3. **해설에서 보기를 '위치'로 가리키지 않는다. 반드시 '내용'으로 가리킨다.**
   두 앱 모두 **보기 순서를 섞어 출제**하므로 위치 지칭은 화면과 어긋나고, 저장 순서상의 정답 위치까지 새어 나갑니다.

   금지 — `①②③④`, "N번 보기", "첫/두/세/네 번째 보기", "마지막 보기", "맨 위/아래 보기"
   허용 — "학번을 GROUP BY 없이 SELECT에 함께 쓴 SQL", "'30, 80, 70…'은", "나머지 세 보기"(개수만 말함)

   단 **문제 지문 안의 번호**(SQL 실행 순서 ①②③, (가)(나)(다))는 보기 번호가 아니므로 해설에서 그대로 씁니다.

   검사 정규식:
   ```
   (첫|둘|두|셋|세|넷|네|마지막|끝|처음|앞|뒤)\s*번?\s*째?\s*(보기|선택지|항목)
   |보기\s*(중\s*)?(첫|두|세|네|마지막|처음)|[①②③④]\s*번?\s*(보기|선택지)
   |[1-4]\s*번\s*(보기|선택지)|보기\s*[1-4]|맨\s*(위|아래)\s*보기
   ```
   현재 남아 있는 검출 4건(`1106`, `3045`, `4104`, 기출 `uid 593`)은 개수만 말하는 **오탐**이라 그대로 둡니다.

4. **`audio/` 를 `rm` 하지 않는다.**

5. **학습 기록 구조를 바꾸면 `sync-codec.js` 도 함께 고친다.** 부호화·병합 규칙이 필드에 직접 묶여 있습니다.

6. **문항이나 해설을 고치면 그 문항이 든 MP3 트랙을 다시 만든다.**
   MP3 는 지문·보기·정답·**해설**을 모두 읽습니다.
   ```bash
   python3 tools/make_audio.py --all --voice 샘플_en-US-AvaMultilingualNeural_영문그대로.mp3 --redo <문항id,...>
   python3 tools/make_audio.py --manifest
   ```
   `--voice` 는 반드시 위 파일명 그대로 주십시오. 다른 목소리를 쓰면 그 트랙만 목소리가 달라집니다.
   (파일명의 `영문그대로` 때문에 `--english keep` 이 자동 적용됩니다.)
   코드·표 문항(`is_mono`)은 오디오에서 제외되므로 해당 id 는 다시 만들 트랙이 없습니다.

   그다음 **두 곳을 모두** 갱신합니다. 바뀐 트랙 이름만 `--only` 로 넘깁니다.
   ```bash
   bash tools/upload_audio_release.sh --only "1과목_01_001-010.mp3,..."
   bash tools/fix_release_mime.sh     --only "1과목_01_001-010.mp3,..."   # Content-Type 확인
   ```
   그리고 `audio/` 의 바뀐 트랙과 `audio-manifest.json`·`audio/manifest.json` 을 커밋합니다.
   릴리스만 갱신하면 기본 경로(`audio/`)로 듣는 사용자는 옛 해설을 계속 듣게 됩니다.

---

## 문항 데이터를 프로그램으로 고칠 때

`data/subject*.js` 는 `addQ([...])` 를 부르는 평범한 JS 입니다. **정규식으로 객체를 파싱하려 들면 깨집니다.**

읽기 — Node `vm` 으로 로드:

```js
const fs=require("fs"), vm=require("vm");
const ctx={console}; ctx.window=ctx; vm.createContext(ctx);
vm.runInContext(fs.readFileSync("data/bank.js","utf8"), ctx);
for(const f of ["subject1","subject2","subject3","subject4","subject5","subject2027"])
  vm.runInContext(fs.readFileSync(`data/${f}.js`,"utf8"), ctx);
const Q = ctx.window.QUESTIONS;   // 636개 (x:1 4개 포함)
```

쓰기 — `"e:" + JSON.stringify(옛값)` 문자열이 파일에 **정확히 1회만** 나오는지 확인한 뒤 치환합니다.

고친 뒤에는 반드시 재검사: 문항 수 636, 보기 4개, 정답 인덱스 0~3, 해설 존재, `k` 가 `index.html` 의 `KMAP` 에 존재, 위 3번 정규식 재검출 0건.

---

## 동작 확인

```bash
python3 -m http.server 8000     # 열고 http://localhost:8000/ 확인
```

서비스 워커 때문에 옛 화면이 보이면 새로고침을 한 번 더 하거나 개발자도구에서 캐시를 비웁니다.

Playwright 로 회귀 검사를 돌릴 때는 **`ThreadingHTTPServer`** 를 쓰세요. 단일 스레드 서버로 띄우면
서비스 워커의 `caches.addAll` 이 요청을 물고 있어 페이지의 다음 요청이 영원히 대기합니다.
헤드리스 브라우저가 자동 요청하는 `favicon.ico` 404 는 무시하십시오.

---

## 커밋

`git add -A` 는 쓰지 마세요. `.gitignore` 에 없는 대용량 폴더(`.release_audio/` 등)가 딸려 올라갑니다.
`git status --short` 로 올라갈 목록을 먼저 확인하고 파일을 하나씩 지정해 add 하십시오.

---

## 답변 방식

- **검증된 사실과 표준에 근거한 내용만.** 출처가 불분명하면 빼거나 "확인되지 않음"으로 적습니다.
- 추론·개인 견해를 넣지 않습니다. 불확실하면 "추가 검증 필요"로 명시합니다.
- 사용자가 특정 문항을 두고 "이해가 안 된다"고 하면, **먼저 개념을 쉽게 풀어 설명하고 그 다음에
  문항·해설 자체의 결함 여부를 확인**하십시오. 실제로 이 경로로 해설 결함 23건을 찾았습니다.
