# 오늘의 기운 — 웹 버전

생년월일만 넣으면 **오늘의 운세**, **오행 분포 그래프**, **사주 인물 특집면(신문 한 장)**, 이번 주 길일·로또 번호까지 한 번에 보여 주는 정적 웹 페이지입니다.
서버·로그인·데이터베이스가 없고, 입력한 이름·생일은 그 기기의 브라우저(`localStorage`)에만 저장됩니다.

## 파일 구성
- `index.html` — 앱 본체 (단일 파일)
- `assets/stems/*.webp` — 십천간(10간) 캐릭터 그림 10장
- `assets/og-preview.jpg` — 카카오톡·SNS 링크 미리보기 그림 (1200×630)
- `assets/icon-180.png` — 홈 화면 아이콘
- `preview-mobile.png` — 휴대폰 미리보기 스크린샷 (배포에는 필요 없음)
- `.nojekyll` — GitHub Pages에서 그대로 정적 파일로 서비스하기 위한 빈 파일

## 올리기
- **GitHub Pages**: 이 폴더를 그대로 올리고 `Settings → Pages → Branch: main / (root)` 저장
- **Netlify Drop / Cloudflare Pages**: `daily-fortune-web.zip`을 끌어다 놓기

## 다른 주소에 올릴 때
`index.html` `<head>`의 `og:url`, `og:image`, `twitter:image` 세 줄 주소만 새 주소로 바꿔 주세요.
(지금은 `https://kk7171214-sudo.github.io/today-energy/` 기준으로 맞춰져 있습니다.)
공유 버튼에 들어가는 링크는 지금 열려 있는 주소(`location.origin + location.pathname`)를 자동으로 쓰기 때문에 바꿀 필요가 없습니다.

## 카톡 공유
- 링크를 카톡으로 보내면 `og-preview.jpg` 카드가 뜨고, 받은 사람은 자기 이름·생일을 넣고 바로 써 볼 수 있어요.
- **고화질 신문 특집면 PNG 저장**은 일반 브라우저에서 바로 내려받기, 카톡 인앱 브라우저에서는 "길게 눌러 사진 저장" 안내 창으로 열려요.
