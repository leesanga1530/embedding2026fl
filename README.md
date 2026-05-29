# Semantic Survival Map Enhanced

이 파일은 GitHub Pages에 바로 올릴 수 있는 단일 HTML 버전입니다.

## 사용 방법

1. `semantic-survival-map-enhanced.html` 파일명을 `index.html`로 바꿉니다.
2. GitHub repository 루트에 업로드합니다.
3. Settings → Pages에서 `Deploy from a branch`, `main`, `/(root)`로 설정합니다.

## 추가된 기능

- 기존 margin-only 해석 로직 수정
- Survival Margin과 KNN 생존 비율을 함께 반영한 해석 문구
- margin과 KNN이 엇갈리는 경우 `혼합형 / 예외적 생존 신호`로 표시
- Python/Colab 출력 JSON 붙여넣기 기능
- 신규 후보 유행어를 파란 별표로 지도에 추가
- 신규 후보와 기존 이웃 TOP 5 연결선 표시
- 신규 후보 우측 패널 상세 해석
- 연도 필터, 이웃선 토글, 후보 localStorage 저장

## Python 출력 JSON 형식

```json
{
  "word": "럭키비키",
  "x": 61.2,
  "y": 18.5,
  "label": 1,
  "margin": 0.041,
  "knn": 0.8,
  "simS": 0.742,
  "simN": 0.701,
  "density": 0.912,
  "year": 2026,
  "neighbors": [10,55,187,310,422]
}
```
