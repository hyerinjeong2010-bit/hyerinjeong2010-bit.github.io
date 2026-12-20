# 《완두콩의 여행》 인터랙티브 웹 — 콩깍지 · 북두칠성

2026 오디세이학교 개인프로젝트 《완두콩의 여행》 전시용 웹입니다.
책 표지의 콩깍지를 누르면 콩깍지가 벌어지고, 속이 비어 있는 자리에서 완두콩 일곱 알이
북두칠성처럼 펼쳐집니다. 완두콩 하나를 누르면 그 이야기가 크림·골드 톤의 창으로 열립니다.

- 외부 라이브러리·외부 웹폰트 요청을 쓰지 않습니다. `index.html` + `assets/` 만 있으면 어디서든 그대로 동작합니다.
  크레딧(`제작 · DIRECTED BY yiruri studio`) 글씨체만 `assets/fonts/` 로컬 woff(OFL)로 들어 있습니다 — 오프라인 미니앱에서도 같은 글씨.
- 표지 그림 한 장에서 투명 PNG/WebP 조각을 뽑아 쓰기 때문에, 그림체와 색이 책과 정확히 같습니다.

## 화면 흐름

1. **홈(닫힌 콩깍지)** — 크림 수채화 종이 위에 표지의 `완두콩의 여행` 제목, 가운데 콩깍지와 우비콩.
   잎 세 장이 아주 천천히 흔들립니다. 아래에 `콩깍지를 눌러 이야기를 열어 보세요`.
   종이 위에는 크림 바탕에서도 바로 눈에 보이는 따뜻한 앤틱골드 별빛·빛방울 33개(`#dust`, 네 갈래 별빛 16 + 빛방울 17)가 콘텐츠 아래 레이어에서 숨 쉬듯 반짝입니다
   (`z-index:1`, `pointer-events:none`, 별빛 14~28px · 빛방울 7~14px, 주기 8.6~15.1초, 최대 불투명도 0.78~0.97, 바닥 불투명도는 피크의 절반, `prefers-reduced-motion` 이면 그리지 않음).
   `우리의 여행에 함께해 주셔서 감사합니다 / 오디세이학교 12기 혜린 드림` 인사는 넓은 화면(721px 이상) 홈에서는 로고 오른쪽에 나란히 있고
   (로고 중심은 그대로), 핸드폰 홈(720px 이하)에서는 로고와 콩깍지 사이에 글을 두지 않도록 감춥니다.
2. **열림(북두칠성)** — 콩깍지가 벌어지며 왼쪽 위 로고 아래로 올라가 작아지고, 인사는 어느 화면에서나 로고 오른쪽에 나란히 남습니다
   (핸드폰에서도 로고 오른쪽 옆 — 세로 구분선 하나를 사이에 두고 두세 줄로 정갈하게).
   일곱 알이 콩깍지에서 튀어나와 커지며 북두칠성 자리에 앉고, 금빛 연결선이 콩깍지 어귀에서 알들을 따라 펼쳐집니다.
   앉은 뒤에는 알마다 제 박자로 살랑이며 흔들리고, 그 움직임에 맞춰 **콩 아래 종이 그림자가 짙고 작게↔넓고 옅게** 오르내리며,
   **금빛 연결선의 양 끝도 흔들리는 콩의 중심을 매 프레임 따라가** 선이 같이 늘었다 줄었다 합니다(frame마다 다시 그림).
   선은 밝은 종이 위에 조용히 얹히는 가느다란 샴페인골드 실(1.1px `#B0914E` 점선 `2 5.5`, 천천히 흐르는 애니메이션)과 아주 옅은 금빛 기운(`2.4px` `#F0CB75` `blur(1.2px)`·`opacity .24`)으로 그리고,
   금빛 숨결과 네 갈래 별빛은 무겁지 않은 샴페인골드(`#FFF6D6 → #E8BD62`)로 옅게 반짝입니다.
   완두콩 이름표(`.lbl`)는 타원 받침 없이 종이 위에 바로 얹는 따뜻한 세피아 갈색(`#52422B`) 글자입니다.
   알은 어떤 순간에도 로고·인사 위로 올라가지 않습니다(머리글 아래 안전선).
3. **이야기 창(오버레이)** — 같은 크림·골드 톤. 인사는 창이 열려도 사라지지 않고, 창은 머리글 아래에서 열립니다.
   왼쪽 위 로고는 창 위에서도 눌러집니다(어디서든 홈으로).
4. **자루 속 완두콩(QR)** — 오른쪽 아래의 `QR` 딱지가 달린 자루 단추(한 알이 빼꼼 움직임)를 누르면
   v4 깔끔 카드 `휴대폰으로 함께하기` QR 창이 열립니다. 깨끗한 크림 카드 위 상단 한 줄에 작은 자루 빼꼼 아이콘(`sack-peek`)과 `휴대폰으로 함께하기` 제목,
   가운데에는 아무것도 가리지 않은 `assets/qr-site.svg`(주소 텍스트·중복 제목 없음), 아래 한 줄 `카메라를 열어 QR 코드를 비추면 전시 웹이 열립니다.`,
   우상단 닫기(×·바깥 누름·ESC). QR은 `https://hyerinjeong2010-bit.github.io/` 를 담고 있습니다. 이야기 창이 열린 동안에는 자루 단추가 조용히 숨습니다.
5. **전체 화면 단추** — 오른쪽 위 음악 단추 옆의 `전체 화면` / `화면 복원` 단추로 전시 화면을 전체 화면으로 켜고 끕니다.
   표준 `requestFullscreen()` 과 WebKit 접두사(`webkitRequestFullscreen`·`webkitExitFullscreen`·`webkitfullscreenchange`)를 함께 다뤄
   아이패드 Safari에서도 동작합니다. iPad·PC(넓은 화면)에서는 아이콘+글자 알약 단추, 핸드폰 폭(560px 이하)에서는 로고·인사와 겹치지 않도록
   음악 단추 아래 36px 원형 아이콘 단추로 내려갑니다(읽기용 이름 `전체 화면으로 보기`).
   전체 화면이 거절되는 환경(아이폰 Safari, 샌드박스 미니앱 iframe 등)에서는 콘솔 오류 없이 잠깐 안내 토스트를 띄웁니다
   — “iPad나 PC 브라우저에서 열거나, Safari 공유 → ‘홈 화면에 추가’로 열어 주세요.”
   전체 화면이 되면 `html.is-fs` 가 붙고(표준·WebKit 접두사 `fullscreenchange`/`webkitfullscreenchange` 에서 `document.fullscreenElement|webkitFullscreenElement` 로 동기화),
   **아이패드 사파리 전체 화면의 닫기 X 버튼을 피합니다**: 실제 화면 사진으로 잰 X 자리(가로 약 18~98px, 세로 약 42~112px)에 여유를 더한
   `128×136px`(`--fs-zone-x/-y`)을 비워 두고, 열린 화면 머리글·콩깍지를 오른쪽 `128px`(`--fs-head-left`)으로 비키며 머리글 위를 최소 `46px`(`--fs-head-top`, `--bt` 로 콩깍지·별자리 시작선까지 함께 내려감)으로 내립니다.
   이야기 창 왼쪽 여백도 같은 만큼 비키고(`@media (min-width:960px)`), `761px` 이하에서는 오른쪽으로 비키면 인사·단추와 부딪히므로 머리글을 X 아래 `136px` 로 내리며,
   `455px` 이하 닫힌 홈에서는 가운데 로고가 X 자리와 겹치지 않게 로고만 `124px` 로 내리고 콩깍지를 `34px` 따라 내립니다. 일반 화면(비전체화면) 레이아웃은 그대로입니다.
   전체 화면 진입·해제 직후와 머리글 이동 전환이 끝난 뒤(`260ms`·`1300ms`) `guardHeader()` 가 다시 돌아 `--head-bottom`·완두콩 안전선·별자리 선을 맞춥니다.

## 폴더 구성

```
woobikong_web/
├── index.html                 모든 화면·스타일·스크립트 (한 파일)
├── assets/
│   ├── logo-title.png/.webp   표지에서 뽑은 題字 + 덩굴 (투명)
│   ├── pod-closed.png/.webp   닫힌 콩깍지 + 우비콩 (풀밭 제거, 잎 3장 분리)
│   ├── pod-open.png/.webp     벌어진 콩깍지, 속은 비어 있음 (같은 실루엣·같은 자세)
│   ├── leaf-a/b/c.png/.webp   흔들리는 잎 조각 (각자의 줄기 지점을 축으로 회전)
│   ├── pea-star.png/.webp     일곱 알이 모두 같은 완두콩 (기본콩)
│   ├── book-cover.jpg         실제 책 앞표지 300dpi 원본(1000px로 축소)
│   ├── green-pea.png/.webp    소책자 표지의 초록 완두콩
│   ├── booklet/page-01.jpg ~ page-19.jpg   소책자 편집본 19쪽 (998×1400 JPEG, 원본 PDF 그대로 · 합계 3.31MB)
│   ├── woobikong.png/.webp    확정 갸우뚱 우비콩
│   ├── coloring-preview.jpg   (이전 A4 세로 8칸 미리보기 — 지금 화면에서는 쓰지 않음)
│   ├── coloring-tilted-line.jpg / coloring-front-line.jpg   우비콩 흑백 선화 도안 2종 (원본 JPG 그대로)
│   ├── coloring-tilted-raincoat.jpg / coloring-front-raincoat.jpg   우비 색칠하기 도안 2종 (원본 JPG 그대로)
│   ├── goods-keyring-pea.jpg / goods-keyring-woobikong.jpg   키링 2종 원본 JPG (반달눈 기본콩 1312×1199 · 갸우뚱 우비콩 1293×1217)
│   ├── goods-korotto-cover.jpg / goods-korotto-sunset.jpg   코롯토 2종 원본 JPG (책 앞표지 591×827 · 책 80–81쪽 노을 장면 1654×827)
│   ├── woobikong-coloring-a4.pdf   (이전 A4 세로 8칸 PDF — 지금 화면에서는 쓰지 않음, 파일만 보관)
│   ├── yeolilgop-song.mp3     〈열일곱의 노래〉 2분 46초
│   ├── spread-truck.jpg / spread-sunset.jpg   제작과정 원화 예시
│   ├── hyerin-author.png/.webp  작가 이야기 캐릭터 그림 (의자에 앉아 마이크를 든 혜린, 758×726)
│   ├── hyerin-pea.jpg         (이전 작가 이야기 액자 자리 — 지금 화면에서는 쓰지 않음)
│   ├── sack-peek.png/.webp    자루에서 빼꼼 내민 완두콩 (QR 단추, 모형 사진에서 오려낸 투명 그림)
│   ├── qr-site.svg            전시 웹 주소 QR (qrcode로 미리 만든 SVG — 외부 의존 없음)
│   ├── fonts/                 크레딧 전용 로컬 글씨체 (OFL)
│   │   ├── cormorant-garamond-500-latin.woff   Cormorant Garamond 500 정체(normal), 라틴 서브셋 (30KB)
│   │   └── OFL-CormorantGaramond.txt            라이선스 원문
│   └── truck.png/.webp        (이전 트럭 시안용 — 지금 화면에서는 쓰지 않음)
└── README.md
```

## 메뉴 연결

| 완두콩 | 여는 창 | 지금 연결된 것 / 채울 자리 |
| --- | --- | --- |
| `01 작가 이야기` | `#author` | 작가 이야기 3문단 + 캐릭터 그림(`hyerin-author`) + 에필로그 인용 |
| `02 제작 과정` | `#process` | 기획 노트 9단계 · 사람/AI 분담 · 판권지 문장 · 원화 2장 |
| `03 그림책` | `#book` | Heyzine 플립북 임베드 + `책 크게 보기`(전체 화면) + 새 창 버튼 |
| `04 소책자 편집본` | `#booklet` | 19쪽 소책자 뷰어 — 이전/다음 · 키보드 ←→ · 좌우 스와이프 · 1~19 점프바 · `크게 보기`(확대 모달) |
| `05 우비콩` | `#character` | 캐릭터 소개 + 함께 만든 작은 굿즈(키링 2종·코롯토 2종 사진 카드 · 책 쪽수 배지) + 실물 사진 자리 |
| `06 음악·영상` | `#music` | `assets/yeolilgop-song.mp3` 실제 재생 + 가사. 영상은 자리만 |
| `07 색칠하기` | `#coloring` | 우비 소개 문구 + 우비콩 도안 4종 2×2 그리드(`coloring-tilted-line`·`coloring-front-line`·`coloring-tilted-raincoat`·`coloring-front-raincoat`, 각 다운로드). A4 세로 8칸 PDF 섹션은 화면에서 제거(자산 파일은 `assets/`에 보관) |

- 일곱 알의 순서는 `01 작가 이야기 → 02 제작 과정 → 03 그림책 → 04 소책자 편집본 → 05 우비콩 → 06 음악·영상 → 07 색칠하기` 이고,
  북두칠성은 손잡이 `01-02-03`에서 국자 그릇 `04-05-06-07`로 이어진 뒤 `07-04` 선이 그릇을 닫습니다
  (`SEGMENTS = [[0,1],[1,2],[2,3],[3,4],[4,5],[5,6],[6,3]]`).
- 주소 뒤에 `#author` `#process` `#book` `#booklet` `#character` `#music` `#coloring` 을 붙이면 그 창이 바로 열립니다 (전시장 QR에 사용 가능).
- `01 그림책` 안의 `책 크게 보기` 를 누르면 플립북이 화면 전체로 커집니다(ESC 또는 오른쪽 위 ×로 닫기).
  레티나(2배) 화면에서 Heyzine 뷰어가 책을 절반 크기로 그리는 경우가 있어, 배율 1.5 이상에서는 iframe을
  2배로 잡고 0.5로 줄여 그리는 보정(`.flip.hidpi`)을 넣었습니다.
- 그림을 바꾸려면 `assets/` 안의 같은 이름 파일을 덮어쓰면 됩니다.

## QR을 다시 만들어야 할 때

`assets/qr-site.svg` 는 Python `qrcode`(ERROR_CORRECT_Q, 조용한 여백 3칸)로 만든 정사각 SVG입니다.
주소가 바뀌면 아래처럼 같은 방식으로 다시 만들고, 휴대폰 카메라나 OpenCV `QRCodeDetector`로 실제로 읽히는지 확인합니다.

```python
import qrcode
URL='https://hyerinjeong2010-bit.github.io/'
qr=qrcode.QRCode(error_correction=qrcode.constants.ERROR_CORRECT_Q, border=0); qr.add_data(URL); qr.make(fit=True)
m=qr.get_matrix(); n=len(m); b=3; size=n+b*2
parts=[]
for y,row in enumerate(m):
    x=0
    while x<n:
        if row[x]:
            x0=x
            while x<n and row[x]: x+=1
            parts.append(f"M{x0+b} {y+b}h{x-x0}v1h-{x-x0}z")
        else: x+=1
open('assets/qr-site.svg','w').write(f'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {size} {size}" width="1000" height="1000" shape-rendering="crispEdges"><rect width="{size}" height="{size}" fill="#FFFDF7"/><path d="{"".join(parts)}" fill="#3A3024"/></svg>')
```

자루 그림(`sack-peek.png/.webp`)은 2026-12-10 ‘자루 빼꼼 완두콩’ 키링 시안(`downloads/sack_peek_acrylic_mockup.png`)의
그림을 그대로 살려, 파란 단색 배경으로 분리한 뒤 투명 PNG로 오려낸 것입니다.

## 그림 조각을 다시 뽑아야 할 때

`assets/` 의 조각들은 `assets/book-cover.jpg` 한 장에서 계산으로 뽑았습니다.

- **잎 위치·축**: `index.html` 의 `.art .la/.lb/.lc` 에 있는 `left/top/width`(콩깍지 상자 기준 %)와
  `--ox/--oy`(그 잎 안에서 회전축 %)로 조정합니다. 콩깍지 그림 자체는 움직이지 않습니다.
- **완두콩 자리**: `.node[data-sheet="..."]{--x;--y}` 값입니다. 가로 화면·세로 화면(태블릿·핸드폰)에
  각각 다른 좌표를 두었고, 연결선은 스크립트(`updateLinesGeometry`)가 매 프레임 알의 실제 중심을 읽어 다시 그립니다.
  이야기 순서를 바꾸면 시트(`data-sheet`)마다 좌표를 옮겨 주고 `SEGMENTS` 도 같은 순서로 맞춥니다.
- **콩깍지 이동·축소**: `body.opened .plant` 의 `left/top/width`. 열린 뒤 크기는 `--pod-w`(화면별로 다름),
  머리글(로고+인사) 아래 `--head-bottom` 바로 밑에 앉습니다.
- **머리글 안전선**: `body.opened` 의 `--head-bottom` = 로고 위쪽 여백 + 로고 높이(너비×0.4992).
  별자리 영역(`body.opened .dipper`)의 `top` 이 이 값에서 시작하고, 스크립트의 `guardHeader()` 가
  실제 측정으로 한 번 더 확인해 어떤 알도 `머리글(로고·인사)과 오른쪽 위 전체 화면·음악 단추` 아래로 내려앉힙니다.
- **완두콩 흔들림**: `.node .pea` 의 `@keyframes sway`(좌우 −6.5~+6.5%, 위로 −17%, 회전 −8°~+7.5°)와
  알마다 다른 주기 `.node[data-sheet="..."]{--dur: 4.3~5.6s}`(같은 값을 그림자도 씀). 흔들림을 키워도 안전선은 그대로 지켜집니다 —
  `guardHeader()` 는 가드를 걸 때 한 주기 전체를 24등분해 훑어, 가장 높이 올라간 순간의 윗끝을 기준으로 알을 내립니다.
- **콩 그림자**: `.node .pwrap > .psh`. `@keyframes shadowSway` 가 콩과 같은 `--dur`·`--bob` 으로 돌며,
  콩이 내려앉는 0%/100%에서 `scale(1.02,.98) opacity .82`, 가장 높이 뜨는 50%에서 `scale(1.46,.68) opacity .28` 로 바뀝니다
  (콩이 높이 뜰수록 그림자가 넓고 옅게). 크기는 `.psh` 의 `width/height/top`, 농도는 `radial-gradient` 색과 키프레임 값으로 조정합니다.
  콩 자체 그림자는 `drop-shadow(0 4px 4px rgba(106,80,34,.22))`, 금빛 숨결(`.pea::after`)은 옅은 샴페인빛(`rgba(240,203,117,…)`, 최대 `opacity .62`)입니다.
- **별자리 연결선**: `#lines` 안에 구간마다 `path.glow`(금빛 기운, `stroke #F0CB75`·`stroke-width 2.4`·`blur(1.2px)`·`opacity .24`)와
  `path.core`(가느다란 실 점선 `stroke #B0914E`·`stroke-width 1.1`·`stroke-dasharray 2 5.5`·`opacity .62`·`@keyframes flow` 6.4초/한 바퀴 −45 = 7.5px×6칸이라 이음새 없음)를 겹칩니다.
  열려 있는 동안 `requestAnimationFrame`(`trackLines()`)이 매 프레임 일곱 알의 실제 중심을 읽어 두 경로의 `d` 와 `viewBox` 를 맞추고,
  `prefers-reduced-motion` 이면 추적·흐름을 멈추고 한 번 그린 자리에 정적으로 둡니다.
- **이름표(`.node .lbl`)**: 타원 받침·테두리·배경을 모두 걷어내 종이 위에 바로 얹습니다. 글자색 `#52422B`, 번호(`i`)는 `--gold(#A9843F)`.
  뒤로 지나는 가느다란 선이 글자 사이로 비치지 않도록 바탕색과 같은 옅은 `text-shadow`(0 0 3px / 0 0 6px `rgba(250,242,225,…)`)만 둘렀습니다(상자·알약 아님).
- **핸드폰 머리글(560px 이하)**: 열린 화면의 `.head` 는 가로 한 줄 — 로고 `--bw: clamp(110px,28vw,136px)` + 8px 간격 + 세로 구분선(`border-left`) + 인사(`.l1 10.5px`, `.l2 9px`, 340px 이하에서는 `10px`/`8.5px`).
  `--head-bottom` = `--bt + --bw × 0.4992`(머리글 높이 = 로고 높이). 인사는 `flex:0 1 auto; min-width:0; white-space:normal; word-break:keep-all` 로 남는 폭만큼 줄바꿈되고,
  `body.opened .head` 너비를 `calc(100vw - 66px)` 로 묶어 오른쪽 위 단추(36px + 오른쪽 여백 10px + 8px 사이)와 겹치지 않습니다.
  닫힌 홈(720px 이하)은 `body:not(.opened) .hello{display:none}` 으로 인사를 감춥니다.

## 확인한 것 (Chromium 헤드리스, 2026-12-17)

- 아이패드 가로 1180×820 / 1366×1024, 아이패드 세로 820×1180, 핸드폰 390×844 / 360×740
  — 콩깍지와 완두콩 일곱 알이 겹치지 않고, 이름표가 화면 밖으로 나가지 않으며, 가로 스크롤이 없음
- **완두콩이 로고·인사 위로 올라가지 않음**: 튀어나오는 동안과 다 앉은 뒤 모두, 프레임마다
  알의 위쪽 끝 > 머리글(로고+인사) 아래 끝을 만족 (5개 화면 크기 모두 위반 0프레임)
- 콘솔 오류 0건 · 404 0건 · 플립북 iframe 실제 렌더링 확인 · 색칠 PDF 저장 확인 · 노래 2분 46초 재생 확인
- 왼쪽 위 로고: 북두칠성 화면에서도, 이야기 창이 열린 상태에서도 눌러 홈(닫힌 콩깍지)으로 복귀
- ESC · 바깥 누름 · 닫기 버튼, Tab 포커스 가둠, 포커스 되돌림, `#book`~`#author` 주소 열기
- 홈에서는 완두콩 일곱 알이 Tab 순서에 끼지 않도록 `visibility:hidden` 처리 (Tab 순서: 로고 → 소리 → 콩깍지)
- `prefers-reduced-motion` 에서는 잎 흔들림·비행·반짝임 없이 바로 펼쳐진 상태로 표시

## 2026-12-19 추가 확인 (Chromium 헤드리스)

- **감사 인사 상시 노출**: 1180×820 · 1366×1024 · 820×1180 · 768×1024 · 1024×768 · 844×390 · 390×844 · 360×740 · 375×667 · 320×640
  — 홈(닫힘)·열림 모두 인사가 보이고 화면 밖으로 나가지 않으며, 로고와 겹치지 않음(넓은 화면은 로고 옆, 560px 이하·좁은 홈은 로고 아래)
  ※ 같은 날 ④에서 바뀜: 핸드폰 닫힌 홈은 인사를 감추고, 열린 화면은 핸드폰에서도 인사를 로고 오른쪽에 나란히 둡니다.
- **머리글 안전선**: 열림 상태에서 알마다 흔들림 한 주기를 48등분해 가장 높은 순간을 재도, 7알 모두 `머리글 아래 + 10px`
  안전선을 지킴 (10개 화면 크기 위반 0). 안전선 위험을 강제로 만들면 `guardHeader()`가 알을 내려 다시 지킴
- **자루 QR 단추**: 홈·열림 모두 오른쪽 아래에 보이고, 콩깍지·잎·안내 문구(실제 글자 범위)·이야기 이름표·yiruri studio와
  겹침 0. 이야기 창이 열리면 단추는 숨음
- **QR 창**: 열리면 QR이 실제로 렌더링되고, 화면을 캡처해 OpenCV `QRCodeDetector`로 읽으면
  `https://hyerinjeong2010-bit.github.io/` 로 정확히 해독됨(10개 화면 크기 모두). ESC · 바깥 누름 · × 로 닫힘,
  닫으면 자루 단추로 포커스 복귀, Tab은 창 안에 머묾. 짧은 가로 화면(높이 520px 이하)은 좌우 2단으로 접힘
- **이야기 창**: 인사를 숨기지 않고, 창은 머리글 아래에서 열림(머리글·인사와 카드 겹침 0). 일곱 이야기·플립북 iframe·
  색칠 PDF 내려받기·〈열일곱의 노래〉(166.2초)·`#music` 주소 열기·로고→홈 복귀·reduced-motion 모두 정상, 콘솔 오류 0 · 같은 주소 404 0
  (헤드리스 환경에서는 외부 Heyzine iframe만 네트워크 밖)

## 2026-12-19 추가 확인 ② — 콩 그림자 · 별자리 선 동적 연동 (Chromium 헤드리스)

- **별자리 선이 콩을 실시간으로 따라감**: 열린 뒤 2.6초를 프레임 단위로 샘플링(1180×820 146프레임 · 820×1180 144프레임 ·
  390×844 157프레임) — 모든 프레임에서 7개 구간 `path.core`의 `d`가 모두 달라짐(프레임별 고유 조합 146/146 · 144/144 · 157/157,
  구간별 고유값 128~155). 두 경로(`glow`·`core`)의 끝점을 같은 순간의 콩 중심과 비교하면 최대 오차 0.06~0.07px.
  한 주기(6초) 동안 선 끝점은 아이패드 8.7×10.9px, 세로 7.5×9.4px, 핸드폰 7.1×8.9px를 오갑니다(7개 구간 모두 같은 폭 — 알마다 주기는 달라 위상이 어긋남).
  `path.core`에 `flow` 애니메이션 7개 모두 동작, `path.glow` 7개·`path.core` 7개 = 14개 경로.
- **그림자 애니메이션**: `.psh` 7개 모두 `shadowSway` 동작, 주기는 각 알의 흔들림 주기와 같음(4.9/4.4/5.3/4.6/5.0/4.3/5.6초).
  2.6초 샘플에서 알마다 `opacity` 0.34~0.92, `scaleX` 1.02~1.46, `scaleY` 0.68~0.98 사이를 오감 —
  알이 가장 높은 순간 `opacity .34 · scale(1.46,.68)`, 가장 낮은 순간 `opacity .92 · scale(1.02,.98)`로 반대로 움직임.
- **머리글 안전선**: 프레임 샘플 위반 0프레임(1180·820p·390), 한 주기 48등분 피크 스윕에서도 7알 모두 `머리글 아래+10px` 안전선을 지킴
  (최소 여유 31.5px / 144.9px / 118.1px). 추가 화면 크기 1366×1024 · 1024×768 · 768×1024 · 844×390 · 360×740 · 375×667 · 320×640
  모두 위반 0(최소 여유 27.7px), 이름표가 화면 밖으로 나가지 않고 가로 스크롤 없음(320px에서는 이름표 좌우 여백을 3px로 줄임).
- **QR 창**: 1180×820 · 820×1180 · 390×844 모두 화면 캡처를 OpenCV `QRCodeDetector`로 읽어 `https://hyerinjeong2010-bit.github.io/` 로 해독, ESC 닫힘.
- **이야기 창·소리·복귀**: 일곱 알 모두 해당 창(그림책 제목 등)이 열리고, 플립북 iframe·색칠 PDF 링크·〈열일곱의 노래〉(166.2초) 정상, 로고 누르면 홈으로 복귀.
  콘솔 오류 0 · 같은 주소 404 0 (헤드리스 환경에서 외부 Heyzine iframe만 네트워크 밖).
- **`prefers-reduced-motion`**: 선·그림자 애니메이션 멈춤, 선은 한 번 그린 자리에 정적으로 남고(끝점 오차 0.04px) `d` 변화 없음.

## 2026-12-19 추가 확인 ③ — 전체 화면 단추 · 일곱 이야기 순서 (Chromium 헤드리스)

- **일곱 이야기 순서**: `01 작가 이야기 → 02 제작 과정 → 03 그림책 → 04 소책자 편집본 → 05 우비콩 → 06 음악·영상 → 07 색칠하기`
  — DOM 순서·이름표·aria-label·창 eyebrow·`#hash` 가 모두 일치(10개 화면 크기), `01~07` 창 모두 정상 열림
  (제목·색칠 PDF 링크·〈열일곱의 노래〉 오디오·플립북 iframe·제작 9단계·작가/캐릭터 내용 확인), 주소 해시 7개로 바로 열기 확인
- **별자리 선**: 7개 구간 `path.core`·`path.glow` 끝점이 같은 순간의 콩 중심과 최대 0.29px 오차,
  구간 순서 `01-02-03-04-05-06-07`(+ `07-04` 그릇 닫힘), 7개 모두 `flow` 점선 흐름, 프레임마다 `d` 변화(동적 추적)
- **겹침 0**: 1180×820 · 1366×1024 · 820×1180 · 768×1024 · 1024×768 · 844×390 · 390×844 · 360×740 · 375×667 · 320×640
  — 알(이름표 포함)끼리 겹침 0, 이름표가 화면 밖으로 나감 0, 전체 화면·음악 단추와 로고·인사·콩깍지·자루·머리글 겹침 0,
  전체 화면 단추·음악 단추 화면 밖 0. 머리글 안전선(`max(머리글 아래, 단추 아래)+10px`)을 흔들림 한 주기 48등분 피크로 재도 위반 0
  (최소 여유 31.5px / 144.9px / 118.0px — 가로·세로·핸드폰, 전체 10개 크기 최소 17.7px). 안전선 위험을 강제로 만들면 `guardHeader()`가 다시 지킴
- **전체 화면 단추**: iPad/PC(넓은 폭)는 아이콘+`전체 화면`/`화면 복원` 알약(103.5×40px), 560px 이하 핸드폰은 음악 단추 아래 36px 원형 아이콘
  (읽기용 이름 유지). 누르면 `requestFullscreen()` → `aria-pressed=true`, 글자 `화면 복원`, 다시 누르면 종료; `document.fullscreenElement` 로 상태 동기화
- **WebKit 접두사 경로**: `requestFullscreen` 이 없는 환경을 흉내 내면 `webkitRequestFullscreen` → `webkitfullscreenchange` → `화면 복원`,
  다시 누르면 `webkitExitFullscreen` → `전체 화면` 으로 돌아옴
- **거절 시 안내**: `requestFullscreen` 이 거부되거나 API 자체가 없는 환경(아이폰 Safari·샌드박스 미니앱 iframe 등)에서 콘솔·페이지 오류 0,
  안내 토스트가 떠서 “iPad나 PC 브라우저 또는 Safari 공유 → ‘홈 화면에 추가’”를 알려 줌(4.6초 뒤 사라짐)
- **그 밖에**: 이야기 창이 열린 채로도 전체 화면 단추가 눌림(창 유지), QR 창은 10개 크기 모두 `https://hyerinjeong2010-bit.github.io/` 로 해독,
  `prefers-reduced-motion` 에서 알 7개 바로 표시·선 정적 유지, 콘솔 오류 0 · 같은 주소 404 0 · 요청 실패 0

## 2026-12-19 추가 확인 ④ — 이름표·별자리 선 고급화 & 감사 문구 로고 옆 배치 (Chromium 헤드리스)

- **핸드폰 닫힌 홈에 가운데 글 없음**: 390×844 · 360×800 · 320×700 · 430×932 · 721 경계에서 `≤720px` 닫힌 홈은 `.hello` 가 `display:none`
  (로고 → 콩깍지 → 안내 문구·자루만). `>720px` 닫힌 홈(768×1024 · 820×1180 · 1180×820 · 1366×1024 · 1440×900 · 844×390)은 인사가 로고 오른쪽에 나란히 있고,
  화면 밖으로 나가지 않으며 전체 화면·음악 단추와 겹침 0.
- **열린 화면 인사는 어디서나 로고 옆**: 390·360·320·430·721·768·820p·844×390·1180·1366·1440 모두 `hello.left > brand.right`,
  세로 구분선 하나만 두고 나란히(로고 아래 구분선 없음). 핸드폰에서 로고 110px(390·360·320) / 120px(430), 인사 10.5px·9px
  — 390·360·320은 `우리의 여행에 함께해 주셔서 / 감사합니다.` 2줄 + `오디세이학교 12기 혜린 드림` 1줄(320은 10px·8.5px로 3줄 유지), 430 이상은 2줄.
  인사와 오른쪽 위 단추 겹침 0(390 기준 8px 여유), 인사와 로고 겹침 0, 인사가 화면 밖으로 나감 0, 두 알·이름표와 겹침 0.
- **이름표**: 7개 모두 `background: none`, `border-radius: 0`, `text-shadow` 는 바탕색(`rgba(250,242,225,…)`)뿐 — 알약·상자 없음. 글자색 `rgb(82,66,43)`,
  일곱 이름표 모두 화면 안, 이름표끼리 겹침 0, 이름표가 화면 밖 0, 가로 스크롤 0.
- **별자리 선**: 14개 경로(`glow` 7 + `core` 7) 모두 `stroke-width 1.1px`·`stroke rgb(176,145,78)`·`dash 2px 5.5px`·`opacity .62`,
  glow `2.4px`·`rgb(240,203,117)`·`opacity .24`·`blur(1.2px)`, `flow` 6.4초. 열린 뒤 프레임 샘플에서 7구간 `d` 가 모두 달라짐(동적 추적 유지),
  같은 순간 콩 중심과 선 끝점 최대 오차 0.06px 이하(모든 화면 크기). 콩 그림자·금빛 숨결·별빛도 옅은 샴페인 톤으로 조정.
- **머리글 안전선**: 11개 화면 크기 모두 알 윗끝 > `max(머리글 아래, 오른쪽 위 단추 아래)` + 5px (핸드폰 390 기준 peaTopMin 197.7 vs 안전선 98).
- **그 밖에**: 모든 화면 크기에서 QR 이 `https://hyerinjeong2010-bit.github.io/` 로 해독, 이야기 창(`03 · 그림책`) 열림 · 로고로 홈 복귀 · 콘솔 오류 0 · 로컬 404 0
  (헤드리스 환경에서 외부 Heyzine CDN 요청만 실패). `prefers-reduced-motion` 에서 선 정적(`flow:none`), 알 7개 바로 표시.

## 2026-12-19 추가 확인 ⑤ — 전체 화면 X 회피 · 작가 이야기 · 배경 반짝임 (Chromium 헤드리스)

- **전체 화면 X 회피**: 1180×820 · 1024×768 · 1280×720 · 390×844에서 `html.is-fs`(전체 화면) + 좌상단 X 버튼 시뮬레이션 박스(12~106 × 34~120px, 사진 실측보다 여유 있게)로 확인
  — X 박스와 로고·머리글·인사·전체 화면/음악 단추·콩깍지·완두콩 겹침 **모두 0**(4개 크기 × 홈/열림 8상태).
  열림 상태 1180×820: 로고 `(128, 46)`–`(305, 134)`, 머리글 아래 `134.3px`, 콩깍지 `x 128–264 · y 148–317`, 별자리 시작 `y 184.3`(일반 화면은 `y 156.4`) — 콩깍지·머리글·인사·단추 겹침 0,
  완두콩 흔들림 한 주기 48등분 피크 최소 여유 30.75px(안전선 `머리글 아래 + 10px`) 위반 0. 1024×768 여유 34.9px · 1280×720 19.65px · 390×844(세로 배치) 107.68px, 모두 위반 0.
  일반 화면(비전체화면)은 수치·레이아웃 모두 그대로. 실제 `requestFullscreen()` 클릭 → `is-fs` 켜짐 → 다시 클릭 → 꺼짐, WebKit 접두사 경로(`webkitRequestFullscreen`→`webkitfullscreenchange`→`webkitExitFullscreen`)도 `is-fs`·`화면 복원` 동기화 확인. 이야기 창(`01 작가 이야기`)은 전체 화면에서도 로고와 겹침 0.
- **`01 작가 소개` → `01 작가 이야기`**: 별 이름표 `01 작가 이야기`, `aria-label="01 작가 이야기 — 혜린"`, `#tpl-author` eyebrow `01 · 작가 이야기`(제목 `혜린`·본문·그림은 그대로), README 표기 동기화. 남은 `작가 소개` 표기 0. ※ ⑨에서 작가 이름을 `혜린(정은서)`로 표기
- **배경 반짝임**: `#dust` 레이어 25개(네 갈래 별빛 9 · 먼지 16), `z-index:1`(무대 `.scene` 2 아래) · `pointer-events:none`, 주기 9.4~16.2초, 크기 5~14px, 최대 불투명도 0.42~0.76의 옅은 샴페인골드.
  시간 표본 10회에서 항상 8~20개가 0.3 이상으로 보였고 화면 대비 차이는 최대 48/765(채널 합) 수준으로 아주 옅음. `prefers-reduced-motion` 에서는 `#dust` 생성 0 · `display:none`, 알 7개 바로 표시. 콘솔 오류 0 · 가로 스크롤 0.
- 대표 스크린샷: `downloads/woobikong_v6_fs_ipad.png`(전체 화면 1180×820 + X 박스 시뮬레이션), `downloads/woobikong_v6_open_ipad.png`, `downloads/woobikong_v6_home_phone.png`, `downloads/woobikong_v6_home_ipad.png`, `downloads/woobikong_v6_home_fs_ipad.png`, `downloads/woobikong_v6_author_fs_ipad.png`

## 2026-12-19 추가 확인 ⑥ — 반짝임 강화 · yiruri studio 크레딧 확대 · 작가 이야기 이미지/문구 (Chromium 헤드리스)

- **배경 반짝임 강화**: `#dust` 33개(네 갈래 별빛 16 · 빛방울 17), 별빛 `14~28px` · 빛방울 `7~14px`.
  별빛 색 `#FFF6D1 → #F8DA86 → #E8BE5A → #C8922D → #A9721B` + `drop-shadow`(5px·1.5px), 빛방울은 가장자리가 투명으로 자연스럽게 번지는 골드 보케.
  최대 불투명도 별빛 `0.86~0.97` · 빛방울 `0.78~0.86`, 주기 `8.6~15.1초`. 꺼지지 않고 밝기가 오르내리는 방식(바닥 = 피크의 절반)으로 바꿔,
  시간 표본 24회(0.65초 간격)에서 언제나 33개 중 **26개 이상이 opacity ≥ 0.45**, 20개 이상이 피크의 60% 이상으로 또렷했습니다(순간 최솟값 0.39).
  `prefers-reduced-motion` 에서는 `#dust` 생성 0 · `display:none` 유지.
- **`yiruri studio` 크레딧**: `font-size:clamp(13px,1.3vw,15.5px)` · `font-weight:600` · `letter-spacing:.16em` · `color:rgba(99,85,58,.88)`(크림 바탕 대비 약 4.9:1) + 밝은 `text-shadow`.
  측정 크기 1180×820 `15.34px` · 1024×768 `13.31px` · 768×1024 `13px`(모바일 ≤560px는 기존대로 숨김). 좌하단 자리 그대로, 안내 문구·자루 QR·머리글·콩깍지·전체 화면 단추와 겹침 0, 화면 밖 0.
- **`01 작가 이야기`**: `assets/hyerin-author.png/.webp`(758×726, 의자에 앉아 마이크를 든 혜린 캐릭터)로 교체.
  크림 매트(`linear-gradient(158deg,#F9EED4,#EFD9A9)` + 얹은 금빛 테두리, 둥근 모서리 16px) 안에 `object-fit:contain`, 그림 자체의 종이색(`#FAF4E5`)과 이어 붙여 잘림 없음.
  임시 캡션 `액자 속 사진 자리` · 안내 `원본 사진과 마지막 인사말은 이 자리에 들어갑니다.` 삭제(둘 다 코드·화면에서 0).
  본문은 확인된 사실 3문단으로 교체 — ① 2026년 오디세이학교에서 보낸 1년을 《완두콩의 여행》이라는 한 권의 동화책으로 엮었습니다. ② 글과 그림 기획부터 편집, 색칠 체험과 작은 굿즈 준비까지 하나씩 직접 만들며 이 전시를 채웠습니다. ③ 별자리의 일곱 완두콩을 눌러 제작 과정부터 그림책, 음악, 색칠하기까지 천천히 둘러보세요. 에필로그 인용문·출처는 그대로.
  카드 폭 780 안에서 그림 212×203px(390×844 핸드폰은 180×172px, 세로 1단 중앙 정렬), 그림 잘림 0 · 가로 넘침 0 · 콘솔 오류 0.
- **회귀 확인**: 1180×820 · 1024×768 · 390×844 × 일반/전체 화면(`html.is-fs`)에서 X 버튼 시뮬레이션 박스와 로고·머리글·인사·단추·콩깍지 겹침 0,
  완두콩 흔들림 한 주기 48등분 피크 여유 30.75px(1180) · 34.9px(1024) · 107.68px(390) 위반 0, 알끼리 겹침 0, 이름표 화면 밖 0, 가로 스크롤 0.
- 대표 스크린샷: `downloads/woobikong_v7_home_ipad.png`, `woobikong_v7_open_ipad.png`, `woobikong_v7_author_ipad.png`, `woobikong_v7_fs_ipad.png`

## 2026-12-19 추가 확인 ⑦ — 크레딧 문구·서체 변경 (`제작 · Directed by yiruri studio`)  ※ 같은 날 ⑧에서 서체·구성을 퓨처큐레이션 방식(고딕 대문자 + 정체 Cormorant Garamond 500)으로 교체

- **문구**: `<div class="credit">` 내용을 `yiruri studio` → `제작 · Directed by yiruri studio`로 변경. 스팬 구성은 `.cr-ko`(제작) · `.cr-dot`(·) · `.cr-by`(Directed by) · `.cr-studio`(yiruri studio), `textContent` = `제작 · Directed by yiruri studio`.
- **서체(로컬 woff, 외부 요청 0)**: 영문은 `Cormorant Garamond` Italic 가변(300~700) `assets/fonts/cormorant-garamond-italic-latin.woff`(49KB), 한글 `제작`은 `Gowun Batang` 400 `assets/fonts/gowun-batang-credit-ko.woff`(1.8KB 서브셋 — `제작· ` 글자만). 미니앱은 폴더에 `.woff2`를 받지 않으므로(허용: css·gif·jpg·js·m4a·mp3·png·svg·ttf·webp·woff) 웹과 미니앱 모두 `.woff` 하나로 같은 파일을 씀. 폴백 `Georgia, "Times New Roman", serif` / `"Noto Serif KR", "AppleMyungjo", "Nanum Myeongjo", serif`. 두 파일 모두 OFL 라이선스 원문을 `assets/fonts/`에 함께 둠.
- **CSS**: `.credit` — `display:flex; align-items:baseline; gap:.5em`, `font-family:"Cormorant Garamond",Georgia,"Times New Roman",serif; font-style:italic; font-weight:500`, `font-size:clamp(15px,1.42vw,18px)` (1180×820 16.756px · 1024×768 15px · 1280×720 18px), `letter-spacing:.01em`, `color:rgba(92,76,48,.88)`, 밝은 `text-shadow`는 유지.
  - `.cr-ko` Gowun Batang 400 · `.84em`(1180에서 14.075px) · `letter-spacing:.3em` · `rgba(105,86,52,.86)`
  - `.cr-dot` 가운뎃점 · `.86em` · `var(--gold)` `#A9843F` · `opacity:.95`
  - `.cr-by` Cormorant Garamond Italic 500 · `.86em`(14.41px) · `letter-spacing:.035em` · `rgba(106,88,56,.84)`
  - `.cr-studio` Cormorant Garamond Italic 600 · `1.08em`(18.10px) · `letter-spacing:.012em` · `rgba(84,66,38,.94)`
  - 좌하단 자리(`left:clamp(14px,2vw,28px); bottom:clamp(12px,1.8vh,20px)`), 560px 이하 숨김 규칙(`.credit{display:none}`)은 기존 그대로.
- **검증(Chromium 헤드리스)**: 1180×820 · 1024×768 · 1280×720 · 390×844 × 홈/열림 × 일반/전체 화면(`html.is-fs`) 모두 `document.fonts` 로드 확인(`Cormorant Garamond italic 300 700` · `Gowun Batang normal 400` loaded, `document.fonts.check` 둘 다 true).
  크레딧과 하단 안내 문구·자루 QR·전체 화면 단추·로고·머리글·콩깍지 겹침 0, 화면 밖 0, 가로 스크롤 0, 콘솔 오류 0 · 요청 실패 0. 390×844(≤560px)는 기존대로 크레딧 숨김. X 버튼 시뮬레이션 박스와 겹침 0. `prefers-reduced-motion` 에서도 정상 표시.
- 대표 스크린샷: `downloads/woobikong_v8_credit_ipad.png`(1180×820 홈, 2x), `downloads/woobikong_v8_credit_crop.png`(크레딧 3x 확대 크롭), `downloads/woobikong_v8_open_ipad.png`, `downloads/woobikong_v8_fs_ipad.png`, `downloads/woobikong_v8_home_phone.png`

## 2026-12-19 추가 확인 ⑧ — QR 창 v4 깔끔 카드 · 퓨처큐레이션 방식 크레딧 · 13인치 화면 스케일 (Chromium 헤드리스)

⑦의 크레딧 문구·서체와 QR 창을 경옥님이 확정한 모습으로 바꾸고, 13인치 태블릿(1366×1024)에서 왜소해 보이지 않도록 다듬었습니다.

- **QR 창 v4 (`#qrLayer`)** — `downloads/woobikong_qr_preview_v4_clean.png`와 같은 구도.
  - 크림·화이트 둥근 카드(1366 460×494 · 1180 380×419 · 390 340×371 · 844×390 가로 2단 460×225), 우상단 닫기(`×`) 원 버튼.
  - 상단 한 줄(가운데 정렬): `assets/sack-peek.webp|png` 작은 아이콘(1366 46px · 1024/1180 40px · 390 38px) + `휴대폰으로 함께하기` 제목(1366 26px · 1180 20.65px · 1024/390 18px).
  - 가운데: 아무것도 가리지 않은 `assets/qr-site.svg` (1366 320px · 1024/1180/390 236px · 844×390 148px), 주소 텍스트·중복 eyebrow 제거.
  - 아래 한 줄: `카메라를 열어 QR 코드를 비추면 전시 웹이 열립니다.` (1366 15px · 1180 13.5px · 1024 11.8px · 390 11.5px).
  - 창 안 글자: `휴대폰으로 함께하기 / 카메라를 열어 QR 코드를 비추면 전시 웹이 열립니다.` — 아이콘·제목과 닫기 버튼 사이 최소 11px(겹침 0). 자루 단추 이름도 `휴대폰으로 함께하기 — QR 코드 열기`.
  - **QR 해독**: 1366×1024 · 1180×820 · 1024×768 · 390×844 · 1440×900 · 844×390 × 일반/전체 화면(`html.is-fs`) 12개 렌더 스크린샷 모두 OpenCV `QRCodeDetector` 로 `https://hyerinjeong2010-bit.github.io/` 정확히 해독.
- **크레딧 — 퓨처큐레이션 웹과 같은 구조**: `<div class="credit">제작 · Directed by <b>yiruri studio</b></div>`
  - `제작 · DIRECTED BY` — `var(--sans)` 600, `text-transform:uppercase`, `letter-spacing:.26em`, `font-size:clamp(10.5px,.88vw,12px)`(1180/1024 10.5px · 1366 12.5px), 따뜨한 앤틱 브라운 `rgba(112,84,36,.96)` (크림 바탕 대미 약 5.3~5.8:1).
  - `yiruri studio` — 기울이지 않은 정체(`font-style:normal`) `Cormorant Garamond` 500, `letter-spacing:.13em`, `font-size:clamp(16px,1.35vw,22px)`(1180/1024 16px · 1366 22px), `rgba(112,78,28,.96)` (대미 약 5.7~6.1:1).
  - 서체 파일은 `assets/fonts/cormorant-garamond-500-latin.woff`(Cormorant Garamond 500 normal, 라틴 서브셋, 30KB, OFL) 하나만 남겼고 이전 Italic·Gowun Batang woff와 OFL은 정리했습니다. 외부 요청 0, 오프라인 미니앱에서도 같은 글씨.
- **13인치 화면 스케일 `@media (min-width:1200px) and (min-height:860px)`** — 1366×1024에서 넓은 화면에 비해 작아 보이던 요소를 키웠습니다(1180×820·1024×768·1280×720·390×844은 그대로).
  - 홈: 로고 392→464×232px, 콩깍지 `--plant-h` 62→65vh(534px), 안내 문구 16.5→19.5px, 인사 13.5/11→16/12.5px, 자루 QR 68→85px, 전체 화면·음악 단추 40→46px.
  - 열림: 로고 196→239px, 콩깍지 156→180px, 완두콩 80→91px(흘들림 포함 101px), 이름표 12→14.5px.
  - 이야기 창: 카드 780→880px, 제목 32→38px, 리드 15.5→17.5px, 본문 15→16.5px, 플립북 384→440px.
  - QR 카드 360→460px·QR 236→320px, 크레딧 12.5/22px.
- **검증**: 1366×1024 · 1180×820 · 1024×768 · 390×844 · 1440×900 · 844×390 × 일반/전체 화면 × 홈/열림/QR/작가 이야기.
  - 완두콩·이름표 끼리 겹침 0, 이름표 화면 밖 0, 가로 스크롤 0, 콘솔 오류 0 · 요청 실패 0 (로컬 404 0).
  - 머리글 안전선(흔들림 48등분 피크): 위반 0프레임 — 최소 여유 1366 38.9/35.2px(일반/전체 화면), 1180 43.0/40.8, 1024 47.2/44.9, 390 102.8/117.7, 1440 27.1/23.3, 844×390 29.2/26.3.
  - 전체 화면 X 시뮬레이션 박스(12~106 × 34~120px)와 로고·머리글·단추·콩깍지 겹침 0(1366·1180·1024·390·1440·844×390 모두).
  - 크레딧·자루·안내·단추·로고·머리글·콩깍지·이름표 겹침 0, `document.fonts`: `Cormorant Garamond normal 500 loaded` · `document.fonts.check('500 22px …')` true, 오프라인(`offline=True`)에서도 로드(요청한 글씨 파일 `cormorant-garamond-500-latin.woff` 하나).
  - 1180×820·1024×768·1440×900·390×844에서는 ⑦ 이전 비율 그대로(390×844는 크레딧 숨김 유지). 핸드폰 390×844의 `01 작가 이야기` 이름표와 흔들리는 `02 제작 과정` 콩 모서리가 순간적으로 6×12px 스치는 것은 이전 버전과 같은 현상.
- 대표 스크린샷: `downloads/woobikong_v9_home_ipad13.png`, `downloads/woobikong_v9_open_ipad13.png`, `downloads/woobikong_v9_qr_ipad13.png`, `downloads/woobikong_v9_qr_phone.png`, `downloads/woobikong_v9_credit_crop.png`

## 2026-12-19 추가 확인 ⑨ — 작가 이야기 이름 표기 `혜린(정은서)`

- **`#tpl-author` 제목**: `<h2 id="card-title">혜린</h2>` → `혜린(정은서)` (eyebrow `01 · 작가 이야기` 그대로).
- **`01 작가 이야기` 별 버튼 읽기 이름**: `aria-label="01 작가 이야기 — 혜린"` → `"01 작가 이야기 — 혜린(정은서)"`.
- **캐릭터 그림 설명**: `alt="의자에 앉아 마이크를 든 혜린 캐릭터 그림"` → `"의자에 앉아 마이크를 든 혜린(정은서) 캐릭터 그림"`.
- 그 밖의 `혜린` 표기(`<title>`·`og:title`, 머리글 인사, 판권지·제작 과정, 음악 크레딧, 소책자 메타)는 그대로 두었습니다.
- 대표 스크린샷: `downloads/woobikong_v10_author_title.png`

## 2026-12-20 추가 확인 ⑩ — 07 색칠하기 A4 세로 8칸 섹션 제거 · 우비 소개 문구

- **`#tpl-coloring` 안내 문구 교체**: `<p class="lead">`를 `비슷해 보이는 완두콩에게 우비는 저마다 다른 개성과 생각을 자유롭게 담아 입히는 옷이에요. 원하는 색과 무늬로 나만의 우비를 꾸며 보세요.`로 바꿈(근거: `#tpl-character` 우비콩 소개의 “저마다 다른 개성과 생각”·“서로 다른 색의 우비도 자유롭게 입힐 수 있었습니다” 문단).
- **A4 8칸 섹션 제거**: `<h3>인쇄용 도안 · A4 세로 8칸</h3>`, `img.preview`(`assets/coloring-preview.jpg`), `.actions`(`assets/woobikong-coloring-a4.pdf` 버튼), 안내 `card-note`를 템플릿에서 삭제해 화면에 보이지 않게 함. 자산 파일 두 개는 `assets/`에 그대로 보관.
- **유지**: 제목(`07 · 색칠 체험` / `나만의 우비콩 꾸미기`), 2×2 도안 4종 그리드와 개별 `다운로드` 버튼, 그 밖의 모든 섹션(01~06, 별자리, QR 창 v4, 크레딧, `혜린(정은서)`).
- 대표 스크린샷: `downloads/woobikong_v11_coloring_ipad13.png`, `downloads/woobikong_v11_coloring_phone.png`

## 2026-12-20 추가 확인 ⑪ — 05 우비콩 함께 만든 작은 굿즈 (키링 2종 · 코롯토 2종)

- **`#tpl-character`**: 상단 캐릭터 소개(`같아 보이지만, 모두 다르게` + `woobikong.png` + 3문단)는 그대로 두고, 그 아래 기존 `굿즈` 목록(`ul.goods`)·안내 `card-note`를 새 굿즈 섹션(`.goods-sec`)으로 교체.
- **원본 이미지 4장 그대로**(리사이즈·재압축 없음, `attachments/2026-12-20/` 원본과 SHA-256 일치):
  - `assets/goods-keyring-pea.jpg` (1312×1199) — 반달눈 기본콩, `활짝 웃으며 두 볼을 감싸 쥔 미니 아크릴 키링` · `50개 제작`
  - `assets/goods-keyring-woobikong.jpg` (1293×1217) — 갸우뚱 우비콩, `노란 우비를 입고 고개를 갸우뚱하며 인사하는 아크릴 키링` · `금색 D링·초록 네잎클로버 참` · `20개 제작`
  - `assets/goods-korotto-cover.jpg` (591×827) — 책 표지, 배지 `책 앞표지 · 1쪽`, `8T 투명 아크릴 자립 스탠드 · 세로 60mm`
  - `assets/goods-korotto-sunset.jpg` (1654×827) — 노을 속 우비콩들, 배지 `책 80–81쪽` + `반짝였던 우리의 열일곱`, `노을을 바라보는 열세 알 가운데 혼자 뒤돌아 마음을 전하는 장면` · `8T 투명 아크릴 자립 스탠드 · 가로 100mm`
- **디자인**: 위쪽 `1px solid rgba(169,132,63,.22)` 구분선 → `<h3>함께 만든 작은 굿즈</h3>` → `<h4 class="goods-sub">키링 2종</h4>` 2열 카드(`.goods-grid`) → `<h4 class="goods-sub">코롯토 2종</h4>` 1열 스택(`.korotto-list`) → 점선 플레이스홀더 `.goods-photo-slot`(`실물 사진은 도착하면 이곳에 추가됩니다.`, HTML 주석 `<!-- 실물 사진 자리 -->`). 07 색칠하기 카드와 같은 흰 바탕·얇은 골드 테두리·둥근 모서리 16px·그림자. 모든 사진 상자 `.goods-shot` 은 원본 비율과 같은 `aspect-ratio`(1312/1199 · 1293/1217 · 591/827 · 1654/827) + `object-fit:contain`.
- **코롯토 배치**: 표지(세로)는 왼쪽 그림 + 오른쪽 글(배지·종류·이름·설명)의 2단 카드(핸드폰 560px 이하에서는 1단 가운데 정렬, 그림 너비 `min(230px,68%)`), 노을(가로)은 1열 와이드 카드로 파노라마를 카드 너비 그대로(1366 748×374 · 1180 658×329 · 390 330×165) 보여 주어 작아 보이지 않게 함.
- **작은 글씨 색**: 종류 라벨 `#8A6A2C`(흰 바탕 대비 5.0:1), 제작 수·규격 `#7E6A3E`(5.2:1), 설명 `#6A5E4A`(6.3:1), 배지 글자 `#6B4F1D` on `rgba(240,203,117,.24)`(6.7:1).
- **검증(Chromium 헤드리스)**: 1366×1024 · 820×1180 · 1180×820 · 390×844 모두 — 4장 로드·원본 해상도(1312×1199 / 1293×1217 / 591×827 / 1654×827), `object-fit:contain`, 상자 비율=원본 비율(오차 <1%), 상자=그림 영역(잘림 0), 카드 밖 넘침 0, 글자 넘침 0, 가로 스크롤 0, 콘솔 오류 0 · 실패 요청 0. 상단 소개 3문단·`woobikong.png` 그대로.
- 대표 스크린샷: `downloads/woobikong_v12_goods_ipad13.png`, `downloads/woobikong_v12_goods_phone.png`

## 2026-12-20 추가 확인 ⑫ — 04 소책자 편집본 19쪽 웹 뷰어

- **PDF → 이미지**: 보내 주신 소책자 출력본 PDF(`612×858.8pt` · 19쪽 · 약 27.5MB)를 PyMuPDF로 쪽마다 렌더링해 `assets/booklet/page-01.jpg` ~ `page-19.jpg`(998×1400, JPEG progressive, 품질 76~80)로 저장. 19장 합계 3,466,292B(3.31MB), 장당 39~220KB(가벼운 흰 바탕 쪽은 작게). 원본 페이지를 그대로 옮겼고 재단선·인쇄 표시는 없으며(여백은 책 디자인 그대로) 그림·글을 새로 그리지 않았습니다.
- **`#tpl-booklet` 전면 교체**: 임시 문구·표지 데모·`준비 중` 버튼을 19쪽 뷰어로 교체. eyebrow `04 · 소책자 편집본`, 제목 `《완두콩의 여행》 소책자`.
- **뷰어 기능** (바닐라 JS, 외부 라이브러리 0, 100% 오프라인):
  - 프레임 안 현재 쪽 `object-fit: contain`(998:1400 비율 유지·잘림 0), 우하단 쪽수 `1 / 19`
  - 이전/다음 버튼(양 끝 비활성) · 키보드 `←`/`→`(Home/End로 첫·끝 쪽)
  - 모바일 좌우 스와이프(44px 이상·가로 우세일 때만 넘김 — 세로 스크롤 방해 없음)
  - 하단 1~19 숫자 점프바(현재 쪽 초록 알약 표시)
  - `크게 보기` — 화면을 가득 채우는 모달: 이전/다음 · `1 / 19` · `확대`/`맞춤`(쪽을 1.9배, 원본 1400px 상한까지 키워 스크롤해 읽기, 그림을 눌러도 전환) · ESC/×로 닫기(모달 먼저, 다시 ESC면 창 닫기)
  - 다음 쪽 미리 불러오기(`new Image()` 캐시로 다음·다다음·이전 쪽을 미리 로딩)
  - 1366×1024(13인치)에서 카드 안에 제목·쪽·점프바·`크게 보기`까지 스크롤 없이 들어오도록 간격 조정(`body.sheet-booklet .card` 위 여백 24px, 13인치 `.bv-frame` 42vh=430px, 프레임 430px 중앙 정렬)
- **검증(Chromium 헤드리스)**: 1366×1024 · 390×844 — 1쪽→2쪽, 10쪽, 19쪽(다음 버튼 비활성), Home/End, 키보드 ←/→, 스와이프(좌·우·세로·짧은 스와이프), 모달 열기·이동·확대/맞춤·ESC 2단계 닫기, 가로 넘침 0, 콘솔 오류 0, 실패 요청 0. 다른 섹션(01~03, 05~07, QR 창, 크레딧) 회귀 0.
- 대표 스크린샷: `downloads/woobikong_v13_booklet_ipad13.png`, `downloads/woobikong_v13_booklet_phone.png`

## 2026-12-20 추가 확인 ⑬ — 소책자 `크게 보기` 모달 풀스크린 수정 (아이패드 사파리 하단 잘림)

- **제보**: 아이패드 사파리에서 `04 소책자 편집본` → `크게 보기`를 누르면 모달 아래가 잘리고 닫기 `×`·하단 바가 보이지 않음.
- **원인**: `#bvModal`이 `<template id="tpl-booklet">` 안에 있어 `.card` 내부에 마운트됐고, 아이패드 사파리의 `.card`(`transform`·`overflow`·`backdrop-filter`)가 CSS containing block이 되어 `position: fixed; inset: 0`이 카드 안에 갇혔습니다.
- **수정**:
  - `#bvModal` 마크업을 템플릿 밖 **`<body>` 직속 자식**(`#qrLayer` 바로 아래)으로 이동. `role="dialog"` `aria-modal="true"` 추가.
  - `.bv-modal` — `z-index: 96`(머리글 `.head`·`.topctl` 80 위), `position: fixed; inset: 0; width: 100%; height: 100vh; height: 100dvh; max-height: 100dvh; overflow: hidden`, 패딩 `max(12px, env(safe-area-inset-top)) clamp(12px, 2.5vw, 28px) max(14px, env(safe-area-inset-bottom))`(머리글 높이 `--head-bottom` 의존 제거, `@media (max-width:560px)`의 `padding-top:100px` 삭제).
  - 모달이 열린 동안 `body.bv-modal-open` — 뒤쪽 스크롤 잠금 + `.head`·`.topctl`·`.sack`·`.hint`·`.credit` 숨김, 닫히면 제거.
  - JS — 모달 요소를 `document`에서 바인딩, `bv.prevs`/`bv.nexts`는 카드 안 버튼과 모달 안 버튼을 합쳐 관리, 모달 클릭 리스너·스와이프 바인딩은 body 직속 모달에 1회 등록. 창 닫기/다른 시트 전환 시 `bvClearModal()`로 `hidden=true`·`open`/`zoomed` 제거·`zoomed=false`·`body.bv-modal-open`/`locked` 제거·인라인 뷰어 visibility 복원. 모달 열린 동안 Tab은 모달 안에서만 순환.
  - 다른 섹션(01~03, 05~07, 별자리, QR 창 v4, 크레딧, `혜린(정은서)`)은 변경 없음.
- **검증(Chromium 헤드리스, 로컬 → 라이브 `?v=14#booklet`)**: `1366×840`(아이패드 사파리 주소창·탭바 높이) · `1366×1024` · `390×844` — `#bvModal.parentElement.tagName === 'BODY'`, 모달 rect `(0, 0, vw, vh)` 정확히 일치, 닫기 `×`·이전/다음·하단 바(`확대`·`1 / 19`)·제목 전부 화면 안쪽(`top>=0`, `bottom<=vh`)이고 `elementFromPoint`로 클릭 가능 확인. 닫기 버튼·ESC·이전/다음·←/→/Home/End·확대/맞춤(버튼·이미지 클릭)·탭 트랩·스와이프(좌/우/세로/확대 중 무시) 정상, 모달 열린 채 다른 시트로 전환 시 초기화 정상, 7개 창·QR 창 회귀 0, 콘솔 오류 0.
- 대표 스크린샷: `downloads/woobikong_v14_modal_ipad_safari.png`(1366×840), `downloads/woobikong_v14_modal_phone.png`(390×844)

## 다음에 할 일

- 원화 이어 붙인 영상 연결 (`tpl-music`)
- 굿즈 실물 사진 (`tpl-character` 의 점선 자리 `.goods-photo-slot`), 장면별 제작 노트·원화 갤러리 (`tpl-process`)

## 로컬에서 보기

```
cd woobikong_web
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```
