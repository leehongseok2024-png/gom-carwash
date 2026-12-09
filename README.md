# 곰출장세차 픽업세차 디테일링 본점 — 홈페이지

안양·군포·과천·의왕 24시 출장 & 픽업 디테일링 단일 랜딩페이지입니다.

## 구성

```
(저장소 루트)
├─ index.html          # 모든 마크업·스타일·스크립트 (외부 파일 의존 없음)
├─ assets/             # 실제 시공 사진 (용량 최적화된 JPEG) + 스튜디오 연출 이미지
│  ├─ hero-01.jpg          히어로 배경 (스튜디오 럭셔리 쿠페, 1600×900)
│  ├─ ba-front-before.jpg  전면 비포 (실제 시공)
│  ├─ ba-front-after.jpg   전면 애프터 (실제 시공)
│  ├─ ba-rear-before.jpg   후면 비포 (실제 시공)
│  ├─ ba-rear-after.jpg    후면 애프터 (실제 시공)
│  ├─ ba-gv80-*.jpg        제네시스 GV80 휠 비포·애프터 (실제 시공, 966×725)
│  ├─ ba-x5-*.jpg          BMW X5 전면 비포·애프터 (실제 시공, 966×725)
│  ├─ ba-620dgt-*.jpg      BMW 620d GT 후면 비포·애프터 (실제 시공, 966×725)
│  ├─ ba-e400-*.jpg        벤츠 E400 카브리올레 휠 비포·애프터 (실제 시공, 966×725)
│  ├─ ba-g90-*.jpg         제네시스 G90 전면 비포·애프터 (실제 시공, 1200×900)
│  ├─ g90-bonnet.jpg       제네시스 G90 도장면 발수코팅 후 보닛 반사 (실제 시공, 1600×900)
│  ├─ ba-avante-cn7-*.jpg  더 뉴 아반떼(CN7) 화이트 픽업 프리미엄 패키지 전면·후면 비포·애프터 (실제 시공, 1200×900)
│  ├─ detail-side.jpg      이용 안내 섹션 (스튜디오 디테일 클로즈업, 1000×1250)
│  ├─ brand-film-v2.mp4    브랜드 필름 v2 (1080×1920 세로, 39초, H.264/AAC, 약 13MB, faststart)
│  ├─ brand-film-v2-poster.jpg  브랜드 필름 포스터 = AFTER 장면 (1080×1920)
│  ├─ brand-film-v2-cover-4x5.jpg  브랜드 필름 SNS 커버 (1080×1350, 페이지에는 미표시·인스타/클립 공용 보관)
│  ├─ promo-shorts.mp4     이전 홍보 숏츠 v1 (1080×1920, 24초, 약 13MB — 현재 미사용·보관용)
│  ├─ promo-poster.jpg     이전 숏츠 v1 포스터 (1080×1920)
│  └─ og.jpg               SNS 공유용 이미지 (1200×630)
```

## 배포 주소

**https://leehongseok2024-png.github.io/gom-carwash/**

GitHub Pages(저장소 `leehongseok2024-png/gom-carwash`, `main` 브랜치 루트)로 배포됩니다.
빌드 과정이 없어 `index.html`과 `assets/`를 그대로 올리면 반영됩니다(반영까지 1~2분).

- 수정 후: 이 폴더에서 `git add -A && git commit -m "..." && git push`
- 다른 호스팅: `index.html`과 `assets/`를 같은 경로에 업로드 (Netlify/Vercel은 폴더 드래그 앤 드롭)

## 수정할 곳 (index.html)

| 항목 | 위치 |
|---|---|
| 네이버 예약 링크 | `booking.naver.com/booking/6/bizes/1401728` (7곳) |
| 전화번호 | `tel:010-5839-3017` / 표기 `010-5839-3017` |
| 패키지·옵션 요금 | `<section id="packages">` |
| 사진 교체 | `assets/`의 파일을 같은 이름으로 바꾸면 됩니다 (히어로 1600×900 · 이용 안내 1000×1250 · 아반떼 비포·애프터 1400×1050 · 갤러리 966×725, JPEG) |
| 주소·운영시간 | `<section id="visit">` 및 하단 footer |

## 참고

- `hero-01.jpg`, `detail-side.jpg`, `og.jpg`는 스튜디오 조명으로 연출한 브랜드 이미지(AI 생성)입니다. **비포·애프터는 아반떼 4장 + 출장·픽업 갤러리 10건(제네시스 GV80·BMW X5·BMW 620d GT·벤츠 E400·제네시스 G90·쉐보레 트랙스·BMW 420i·BMW 620d GT 석회수·더 뉴 아반떼 MD·더 뉴 아반떼 CN7) 모두 실제 시공 사진**이므로, 실제 시공 사례를 보여줘야 하는 자리에는 이 사진들을 사용하세요.
- 폰트(Pretendard, Noto Sans/Serif KR, Cormorant Garamond)는 CDN에서 불러옵니다. 네트워크가 없으면 시스템 폰트로 대체됩니다.
- 비포/애프터 슬라이더는 마우스 드래그, 터치, 키보드(←/→, Home/End)로 조작할 수 있습니다.
- 모바일 하단 고정 바(전화·예약)는 760px 이하에서 표시됩니다.
- 쇼릴(`<section id="showreel">`)에는 브랜드 필름 v2 「빛을 되돌리는 디테일링」이 네이티브 플레이어(controls, playsinline, preload="metadata")로 들어가 있습니다. 음소거를 강제하지 않아 재생 버튼을 누르면 소리와 함께 재생됩니다. 영상을 교체할 때는 `assets/brand-film-v2.mp4`와 포스터 `assets/brand-film-v2-poster.jpg`를 같은 이름으로 바꾸면 됩니다(세로 9:16 권장). 히어로의 「브랜드 필름 39초」 버튼도 같은 섹션으로 연결됩니다.
- 브랜드 필름 v2는 마스터(1080×1920, 39.27초)에서 CRF 24 · 2.4Mbps · AAC 160k · faststart로 웹 최적화했습니다(13MB). 원본 마스터와 업로드용 고화질본은 저장소에 넣지 않았습니다.
