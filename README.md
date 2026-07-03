# HEIC · Live Photo 변환기

아이폰 사진(**HEIC/HEIF**)을 **JPG · PNG · WEBP**로 변환하고, **라이브 포토(HEIC + MOV)**를 쌍으로 묶어 영상을 미리보고 **MOV/MP4**로 내보내는 웹 도구입니다.

**모든 처리는 브라우저 안에서만 실행됩니다 — 파일이 서버로 전송되지 않습니다.** 단일 HTML 파일이라 별도 설치가 필요 없습니다.

## 사용법

1. [`index.html`](index.html)을 브라우저로 엽니다 (더블클릭).
2. HEIC · MOV 파일을 드래그앤드롭하거나 클릭해서 선택합니다.
3. 출력 포맷(JPG/PNG/WEBP)과 품질을 고른 뒤 **사진 전체 변환**을 누릅니다.
4. 개별 다운로드 또는 **변환 이미지 ZIP**으로 한 번에 받습니다.

> 최초 실행 시 CDN에서 라이브러리를 받으므로 인터넷 연결이 필요합니다.

## 라이브 포토(Live Photo)에 대하여

아이폰 라이브 포토는 원래 **정지 이미지(`.HEIC`)**와 **움직이는 영상(`.MOV`)** 두 파일로 저장됩니다 (영상은 HEIC 안에 들어있지 않습니다). AirDrop이나 원본 내보내기로 받은 **HEIC와 MOV를 함께 넣으면**, 같은 파일명끼리 하나의 `LIVE PHOTO` 카드로 묶어 보여줍니다. 카드에서 영상을 재생하고 **MOV 원본** 다운로드 또는 **MP4 변환**을 할 수 있습니다.

## 주요 기능

- HEIC/HEIF → JPG · PNG · WEBP 변환 (품질 조절)
- 드래그앤드롭 · 다중 파일 배치 처리 · ZIP 일괄 다운로드
- 같은 이름의 HEIC + MOV를 라이브 포토 쌍으로 자동 그룹핑
- 라이브 포토 영상 미리보기, MOV 원본 다운로드, MP4 변환
- EXIF 방향 보정, JPEG 흰 배경 처리 등 품질 디테일 반영

## 기술 스택

| 기능 | 라이브러리 |
|------|-----------|
| HEIC 디코딩 | [heic2any](https://github.com/alexcorvi/heic2any) (libheif) |
| 이미지 재인코딩 | 브라우저 Canvas API (`toBlob`) |
| MOV → MP4 | [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) (지연 로딩) |
| ZIP 묶기 | [JSZip](https://stuk.github.io/jszip/) |

## 알려진 한계

- 쌍 묶기는 **파일명 기준**입니다. 일부 클라우드 다운로드처럼 이름이 달라진 경우 각각 별도 카드로 표시됩니다.
- **Firefox**는 MOV 미리보기 재생을 못 할 수 있습니다 (다운로드는 가능).
- MP4 변환은 ffmpeg 코어(~25MB)를 처음 한 번 내려받습니다. `file://`에서 로드에 실패하면 로컬 서버(`python -m http.server`)로 여는 것을 권장합니다.

## 라이선스

MIT
