# 구미시 CCTV 분포 지도

구미시청 종합지도서비스의 다목적CCTV 2,112개 지점(카메라 4,321대)을 지도에 표시하고, 기준연도·내구연한에 따라 교체 시기를 색으로 구분합니다.

- 지도: https://datadashboard3.github.io/gumi-cctv-map/
- 데이터: 구미시청 종합지도서비스 「다목적CCTV」 (https://www.gumi.go.kr/map/main.do?searchCateFIdx=79), 2026-11-26 수집
- 설치연도: 관리번호 앞 두 자리 (예: 14-1-10-1 → 2014년). 추정값은 쓰지 않음
  - 연도 확인 1,893곳 (카메라 3,956대, 2006~2025년)
  - 관리번호가 시설명이라 연도를 알 수 없는 곳 219곳 (카메라 365대) → "관리번호에 연도 없음"으로 별도 표시
- 행정동 경계: vuski/admdongkor ver20261001 · 배경지도: © OpenStreetMap contributors
