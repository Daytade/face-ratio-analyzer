# Face Ratio Analyzer

정면 얼굴 사진의 **상·중·하안부(facial thirds) 비율**과 얼굴 길이·턱 비중을 브라우저에서 측정하는 웹앱.
사진은 **서버로 전송되지 않고 기기 안에서만** 분석됩니다 (MediaPipe FaceLandmarker, on-device).

- 단일 정적 `index.html` (바닐라 JS, ES module + CDN)
- 헤어라인 자동 검출(세그멘테이션) + 4선 드래그 보정
- 좌우 반전·세로선·비율선 토글, 결과 공유/저장

by 패션플래닛
