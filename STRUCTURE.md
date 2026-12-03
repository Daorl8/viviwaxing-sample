# STRUCTURE · viviwaxing-sample (v0.1 · 원페이지 · Soft Cocoa)

```
viviwaxing-sample/
├─ index.html               단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml            name = viviwaxing-sample → viviwaxing-sample.lgt3232.workers.dev
├─ .assetsignore            img/ · _old/ · 문서 · _deploy 배포 제외
├─ vv-prata-v01.woff2       영문 세리프(Prata 400 · 라틴만)
├─ vv-pretendard-v01.woff2  본문 · 한글(Pretendard 300–700 · JS 문장 포함)
├─ vv-curtain.webp          히어로 배경(img #5 위쪽 커튼 · 흐리게 · 채도 낮춤)
├─ vv-lycon.webp            Care 사진(img #5 왼쪽 아래 라이콘 워머 · 4:5)
├─ og-vivi.jpg · favicon.png
├─ img/                     원본 98장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(커튼 배경 + `.now` 시각 카드) → `#space`(4칸 + 조명 문장) → `#care`(띠 · 사진 + 원칙 3) → `#price` → `#booking`(띠 · 3단계 + 버튼) → `#visit` → 푸터 + `.quick`.

## 규칙
- 색: 크림 #FAF6F1 · 밀크 #F1E8DE · 짙은 브라운 #4E3A2F(버튼 · 글자 포인트) · 코코아 #7D604E(영문 라벨 · 번호 · 크림 5.3 · 밀크 4.7).
- Prata 400 · 숫자 lining(R-66) · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 메뉴 nowrap · 899.98(R-70) · 카드 수 열 맞춤(R-69: 공간 4 · 예약 3) · 모서리 2px.
- 시각 카드: Intl(Asia/Seoul) · 22–09시 = 심야 안내 · 30초 갱신(setInterval) · Intl 실패 시 「24H」.

## 링크
- 카카오톡 채널 pf.kakao.com/_xexakYxb · 톡톡 talk.naver.com/w4za8v · 전화 010-5628-2981 · 인스타 @viviwaxing · 블로그 kbb0190 · 네이버 지도 1908440994
