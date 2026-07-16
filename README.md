# Readability Lab

동일한 경제 전문 뉴스에 여러 가독성 디자인을 적용하고 비교할 수 있는 인터랙티브 웹 앱입니다.

## Live Demo

[경제 뉴스 읽기 실험실 실행하기](https://economic-reading-lab.alfpooh.chatgpt.site)

## 주요 기능

- 11가지 읽기 방식 비교
- 탭과 이전·다음 버튼을 이용한 화면 전환
- 키보드 좌우 방향키 지원
- 데스크톱·모바일 반응형 레이아웃
- Open Sans KR 기반 타이포그래피
- 단일 Static HTML 실행 및 배포 지원

## Reading Methods

1. **Semantic Bold** — 핵심 주체·행동·수치·결론 강조
2. **Korean Bionic** — 어절의 첫 글자부터 `800 → 600 → 400`의 3단계 굵기 적용
3. **Reading Gradient** — 문장 시작에서 끝으로 점진적인 명암 적용
4. **Phrase Chunking** — 긍정·부정/위험·통계·주체·정책/전망의 5색 의미 분절
5. **Focus Line** — 선택 문단을 강조하고 흐린 문단의 핵심어는 원래 색으로 유지
6. **Reading Ruler** — 현재 읽는 문단을 색상 밴드로 안내
7. **Anchor Words** — 문장별 대표 단어에 시각적 앵커 적용
8. **Progressive Disclosure** — 한 줄 요약, 핵심 포인트, 전체 기사의 단계별 공개
9. **Dual-Speed Text** — 크기·농도·들여쓰기를 이용한 3단계 정보 위계
10. **Rhythm Typography** — 굵기·크기·간격으로 문장의 리듬 표현
11. **AI Adaptive Reading** — 하나의 어절을 순차적으로 안내하는 카라오케형 밑줄

## Static HTML 실행

`economic-reading-lab-static.html` 파일을 내려받아 브라우저에서 열면 됩니다. 별도의 설치나 빌드 과정이 필요하지 않습니다.

```text
economic-reading-lab-static.html
```

웹 서버, GitHub Pages, Netlify, Vercel 등의 정적 호스팅에도 그대로 업로드할 수 있습니다.

## GitHub Pages 배포

1. `economic-reading-lab-static.html`의 파일명을 `index.html`로 변경합니다.
2. GitHub 저장소의 기본 브랜치에 업로드합니다.
3. **Settings → Pages**로 이동합니다.
4. 배포 소스를 기본 브랜치의 루트 폴더로 지정합니다.

## 조작 방법

- 왼쪽 탭 또는 상단의 가로 탭으로 읽기 방식 선택
- 화면 하단 버튼으로 이전·다음 방식 이동
- 키보드 `←`, `→` 방향키로 방식 전환
- Adaptive Reading의 슬라이더로 카라오케 읽기 속도 조절

## License

개인 연구, 교육 및 프로토타이핑 목적으로 사용할 수 있습니다. 상업적 사용 시 별도의 라이선스 정책을 지정하는 것을 권장합니다.
