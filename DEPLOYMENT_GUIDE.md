# TKD Universe — 배포 가이드

**대상 파일**: `step-dojo-challenge-v13.html` (단일 HTML, 외부 의존 없음)
**소요 시간**: 5분
**비용**: $0 (Vercel 무료 플랜 + GitHub 무료)
**최종 URL 예상**: `https://tkd-universe-game.vercel.app`

---

## 1단계: GitHub 레포 생성 (1분)

### 1-1. 새 레포 만들기
1. https://github.com/new 접속
2. 설정:
   - **Repository name**: `tkd-universe-game`
   - **Owner**: `STEPNEXT-US` (조직) 또는 본인 계정
   - **Description**: `TKD Universe - Dojo Challenge: 태권도 반응 게임 (STEP 에코시스템 데모)`
   - **Visibility**: **Public** (Vercel 무료 플랜은 Public 레포만 자동 배포)
   - **Add README**: ✅ 체크
   - **License**: 선택 (MIT 권장 또는 비워두기)
3. `Create repository` 클릭

---

## 2단계: 파일 업로드 (1분)

GitHub 웹에서 직접 업로드하는 가장 간단한 방법:

### 2-1. 파일 준비
다운로드한 파일 `step-dojo-challenge-v13.html`을 **`index.html`로 이름 변경**합니다.

> ⚠️ 중요: Vercel/GitHub Pages 모두 **`index.html`을 자동으로 루트 페이지로 인식**합니다. 파일명을 `index.html`로 바꿔야 도메인 루트(`/`)에서 바로 게임이 열립니다. 안 바꾸면 `/step-dojo-challenge-v13.html` 같은 추한 URL이 됩니다.

### 2-2. 업로드
1. 방금 만든 레포 페이지(`https://github.com/STEPNEXT-US/tkd-universe-game`) 접속
2. `Add file` → `Upload files` 클릭
3. `index.html` 파일을 드래그앤드롭
4. 커밋 메시지: `feat: initial release v13 - dojo challenge mvp`
5. `Commit changes` 클릭

업로드 완료 시 레포 루트에 `index.html`과 `README.md` 두 파일이 보여야 합니다.

---

## 3단계: README.md 업데이트 (1분, 선택사항이지만 권장)

레포 루트의 README.md를 클릭 → 연필 아이콘으로 편집 → 아래 내용으로 교체:

```markdown
# 🥋 TKD Universe - Dojo Challenge

태권도 동작 반응 게임. STEP 에코시스템의 마케팅 데모 자산.

🎮 **플레이**: https://tkd-universe-game.vercel.app

## 게임 소개

- 5가지 태권도 동작 (앞차기/옆차기/돌려차기/막기/기합)을 구령에 맞춰 반응
- 4명의 원소 캐릭터 선택 가능 (Fire/Water/Wind/Lightning)
- 일반 모드 (라이프 3개) / 챌린지 모드 (60초 랭킹)
- 콤보 시스템 + 격파 보너스 + 등급 평가 (S/A/B/C/D)

## 기술

- 단일 HTML 파일 (외부 의존: Pretendard 폰트 CDN만)
- Vanilla JS, Web Audio API, Canvas 2D
- 모바일 우선 반응형 (iPhone SE ~ Pro Max)
- localStorage 기반 로컬 랭킹

## 라이선스

© 2026 STEPNEXT. 무단 복제 및 재배포 금지.
```

저장: 페이지 하단 `Commit changes`.

---

## 4단계: Vercel 연결 + 자동 배포 (2분)

### 4-1. Vercel 로그인
1. https://vercel.com 접속
2. step-blueprint, step-demo 만드실 때 쓰던 계정으로 로그인 (GitHub 계정 권장)

### 4-2. 새 프로젝트 가져오기
1. 대시보드 우상단 `Add New...` → `Project` 클릭
2. `Import Git Repository` 섹션에서 방금 만든 `tkd-universe-game` 찾기
   - 안 보이면 `Adjust GitHub App Permissions` → 조직(`STEPNEXT-US`) 선택 → 레포 권한 추가
3. 레포 옆 `Import` 클릭

### 4-3. 프로젝트 설정 (모두 기본값)
중요: **모든 설정 그대로 두세요**. 단일 HTML이라 빌드 단계 없음.

| 항목 | 값 |
|------|-----|
| Project Name | `tkd-universe-game` (자동) |
| Framework Preset | `Other` (자동 감지) |
| Root Directory | `./` (그대로) |
| Build Command | (비워둠) |
| Output Directory | (비워둠) |
| Install Command | (비워둠) |

`Deploy` 클릭.

### 4-4. 배포 완료 (30초~1분 대기)
- 빌드 로그 → "Deployment Ready"
- URL 확인: `https://tkd-universe-game.vercel.app` (또는 비슷한 이름)

축하합니다. 배포 완료입니다.

---

## 5단계: 모바일에서 직접 테스트

배포된 URL을 핸드폰에서 열어보세요:
1. iOS Safari / Android Chrome으로 URL 입력
2. 게임 실행 확인:
   - 인트로 풀블리드 ✓
   - 모드 → 캐릭터 → 게임 → 결과 전체 흐름 ✓
   - 사운드 (헤드폰 권장) ✓
   - 진동 ✓
3. 홈 화면에 추가 (선택사항):
   - iOS: 공유 → "홈 화면에 추가"
   - Android: 메뉴 → "홈 화면에 추가"
   - 앱처럼 전체화면으로 실행됨

---

## 6단계 (선택): 커스텀 도메인 연결

`.vercel.app` 대신 `tkd.stepnext.com` 같은 도메인 쓰고 싶으시면:

1. Vercel 프로젝트 → `Settings` → `Domains`
2. 원하는 도메인 입력 → `Add`
3. Vercel이 안내하는 DNS 설정값(CNAME 또는 A 레코드)을 도메인 등록업체(Cloudflare, GoDaddy 등)에서 추가
4. 5~10분 대기 후 자동 SSL 발급 + 연결

> 도메인 추천: `tkd.stepnext.com` (서브도메인) 또는 `tkduniverse.com` (신규 구매 ~$12/년)

---

## 향후 업데이트 워크플로

코드 수정해서 v14, v15 만들 때:

### 방법 A: GitHub 웹에서 직접 업로드 (간단)
1. 레포의 `index.html` 클릭 → 연필 아이콘 → 새 코드 붙여넣기
2. 또는 `Add file` → 같은 이름 `index.html` 업로드 (자동 덮어쓰기)
3. 커밋 → Vercel 자동 재배포 (1분 내)

### 방법 B: 로컬 Git (정통)
```bash
# 처음 한 번만
git clone https://github.com/STEPNEXT-US/tkd-universe-game.git
cd tkd-universe-game

# 이후 매 업데이트마다
# (새 v14 파일을 index.html로 덮어쓴 후)
git add index.html
git commit -m "feat: v14 - <변경 내용>"
git push
# → Vercel 자동 재배포
```

---

## 트러블슈팅

### 문제 1: Vercel에서 레포가 안 보임
→ Vercel의 GitHub 연동 권한 부족. `Adjust GitHub App Permissions`에서 조직/레포 추가.

### 문제 2: 배포 후 게임 안 열림 / 빈 화면
→ 파일명이 `index.html`이 아닐 가능성. 레포에서 파일명 확인.

### 문제 3: 폰트가 깨짐 (Pretendard 로딩 실패)
→ Pretendard는 jsdelivr CDN에서 가져옴. 보통 정상이지만 가끔 CDN 일시 장애 시 시스템 폰트로 폴백 (그래도 작동).
→ 영구 해결 원하면: 폰트 base64 인라인. 다만 파일이 200KB 더 늘어남. 추천 안 함.

### 문제 4: iOS Safari에서 사운드 안 남
→ Web Audio API는 사용자 첫 인터랙션 후에만 작동. 첫 화면 터치/탭 후엔 정상. (정상 동작)

### 문제 5: Android에서 진동 안 함
→ 일부 Android 브라우저(특히 Samsung Internet)는 vibrate API 비활성화. 시스템 설정에서 진동 권한 확인.

---

## 5명 테스트 시나리오 (배포 후)

배포 완료 후 다음 가이드로 5명에게 테스트 부탁:

```
🥋 TKD Universe 베타 테스트 부탁드립니다

링크: https://tkd-universe-game.vercel.app
(헤드폰 + 가로 안 돌리고 세로로 플레이)

3판 정도 해보시고 아래 답변 부탁:
1. 첫 인상은? (예쁜가/촌스러운가/딱히)
2. 게임 어려움은? (너무 쉽다/딱 좋다/너무 어렵다)
3. 가장 좋았던 점 1가지
4. 가장 거슬린 점 1가지
5. 도장에 이런 게임 있으면 가입하고 싶을까? (예/아니요/관계없음)
```

응답 모이면 v14 우선순위 잡을 수 있습니다.

---

## 체크리스트 요약

- [ ] GitHub 레포 생성 (`tkd-universe-game`, public)
- [ ] `step-dojo-challenge-v13.html` → `index.html`로 이름 변경 후 업로드
- [ ] README.md 업데이트
- [ ] Vercel 프로젝트 연결 (모든 설정 기본값)
- [ ] 배포된 URL 확인
- [ ] 모바일에서 직접 테스트
- [ ] (선택) 커스텀 도메인 연결
- [ ] 5명에게 테스트 링크 전달
