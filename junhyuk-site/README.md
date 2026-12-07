# Im Jun Hyuk 개인 사이트

Astro로 만든 정적 사이트입니다. GitHub Pages(`jhim2003.github.io`)로 무료로 운영합니다. 한 번 설정해 두면 이후로는 GitHub에서 파일을 고치기만 해도 1분 안에 사이트에 반영됩니다.

---

## 1. 내용 고치기 (여기만 알면 됩니다)

| 고칠 것 | 파일 |
|---|---|
| 이름, 메일, 프로필 사진 | `src/config.ts` 의 `SITE` |
| Experience 칸 (학력·활동) | `src/config.ts` 의 `EXPERIENCE` |
| Personal 칸 (인스타·블로그 등) | `src/config.ts` 의 `PERSONAL` |
| Projects 칸 | `src/pages/projects/` 에 `.md` 파일 추가 |
| 사이트 주소 | `astro.config.mjs` 의 `site` |

`[대괄호]` 로 된 부분이 채워 넣을 자리입니다.

### 프로젝트 추가하는 법

1. `src/pages/projects/_예시.md` 를 복사합니다.
2. 파일 이름을 영어로 바꿉니다. 이름 앞의 `_` 는 빼야 합니다. (예: `econ-dashboard.md`)
   이 이름이 주소가 됩니다. → `내도메인/projects/econ-dashboard`
3. 맨 위 `title`(제목), `summary`(한 줄 설명), `status`(진행 중/완료 표시)와 본문을 고칩니다.

저장하면 첫 화면 Projects 칸에 카드로 자동 추가되고, "Winter project" 임시 카드는 저절로 사라집니다.

`.md` 파일은 마크다운 문법입니다. `#` 은 제목, `-` 는 목록, `[글자](주소)` 는 링크입니다.

---

## 2. GitHub에 올리기 (처음 한 번)

1. https://github.com 에 jhim2003 계정으로 로그인합니다.
2. 오른쪽 위 `+` → **New repository** 를 누릅니다.
3. Repository name 을 **반드시 `jhim2003.github.io`** 로 입력합니다. 한 글자라도 다르면 주소가 달라집니다.
   **Public** 으로 두고 **Create repository** 를 누릅니다.
4. **uploading an existing file** 링크를 누르고, 압축을 푼 폴더 **안의 내용물 전체**를 끌어다 놓은 뒤 **Commit changes** 를 누릅니다.

> ⚠️ `.github` 폴더는 숨김 폴더라서 빠지기 쉽습니다.
> - Mac: Finder에서 `Cmd + Shift + .` 을 누르면 숨김 폴더가 보입니다. 같이 끌어다 놓으세요.
> - Windows: 탐색기 → 보기 → **숨긴 항목** 을 켜세요.
>
> 올린 뒤 저장소 첫 화면에 `.github` 폴더가 보이면 성공입니다.

## 3. GitHub Pages 켜기 (처음 한 번)

1. 저장소의 **Settings → Pages** 로 갑니다.
2. **Source** 를 **GitHub Actions** 로 바꿉니다.
3. 저장소 위쪽 **Actions** 탭 → 왼쪽 **Deploy to GitHub Pages** → **Run workflow** 를 누릅니다.
4. 1~2분 뒤 초록색 체크가 뜨면 https://jhim2003.github.io 로 사이트가 열립니다.

이후로는 GitHub에서 파일을 고치고 **Commit** 만 누르면 자동으로 다시 배포됩니다.
(GitHub 웹에서 파일 열기 → 연필 아이콘 → 수정 → Commit changes)

## 4. 나중에 도메인 연결하기 (선택)

1. 가비아, Cloudflare, Namecheap 등에서 도메인을 삽니다.
2. 저장소 **Settings → Pages → Custom domain** 에 도메인을 입력합니다.
3. GitHub 안내에 나오는 DNS 값을 도메인 산 곳의 DNS 설정에 입력합니다.
4. 연결되면 `astro.config.mjs` 의 `site` 도 그 주소로 바꿔 주세요.

---

## (선택) 내 컴퓨터에서 미리 보기

Node.js를 설치한 뒤 이 폴더에서 아래 명령을 실행합니다.

```
npm install
npm run dev
```

브라우저에서 http://localhost:4321 을 열면 미리 볼 수 있습니다.
