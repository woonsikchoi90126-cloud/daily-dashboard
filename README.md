# 데일리 현황판

최운식님의 모바일 홈 화면용 데일리 대시보드입니다. 네 채널의 최신 기록 4건씩을 한 화면에 모아 보여 줍니다.

- ✉️ Gmail 주요 알림
- 📢 창업 지원금 공고 현황
- 🐙 GitHub 저장소 활동
- ✍️ 블로그(mymoneycheck.co.kr) 최신 글

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 대시보드 화면 (Tailwind CDN, 모바일 우선 480px) |
| `data.json` | 화면에 표시되는 실제 기록 (`updated_at` + 채널별 `items` 4건) |
| `manifest.json` | 홈 화면 추가(PWA) 설정 |
| `icon.png`, `icon-192.png` | 앱 아이콘 |

`index.html`은 `./data.json?v=<timestamp>`를 fetch해 렌더링합니다. 따라서 **`data.json`만 갱신해서 올리면** 사이트는 항상 최신 기록을 보여 줍니다. 매일 오전 9시에 자동으로 `data.json`을 갱신하는 작업이 별도로 등록되어 있습니다.

## 홈 화면에 추가

- **Android(Chrome)**: 주소창 오른쪽 ⋮ → "홈 화면에 추가"
- **iPhone(Safari)**: 공유 → "홈 화면에 추가"

## 배포

GitHub Pages 또는 Netlify에 이 폴더를 그대로 올리면 됩니다(빌드 과정 없음).
