# IMU Attitude Estimator

가속도계와 자이로스코프의 CSV 측정값을 상보 필터로 결합해 Roll과 Pitch를 추정하는 정적 웹앱입니다.

## 실행
`index.html`을 브라우저에서 열면 실행할 수 있습니다. 별도의 서버나 설치 과정은 필요하지 않습니다.

## 입력 CSV 형식

IMU CSV에는 다음 열이 필요합니다.
- `GPS TOW (s)`
- `Acc X (m/s^2)`, `Acc Y (m/s^2)`, `Acc Z (m/s^2)`
- `Ang Rate X (deg/s)`, `Ang Rate Y (deg/s)`, `Ang Rate Z (deg/s)`

기준 자세 CSV는 선택 사항이며, 업로드할 경우 다음 열이 필요합니다.
- `GPS TOW (s)`
- `Roll (deg)`, `Pitch (deg)`

## 주요 기능
- 초기 정지 구간에서 자이로스코프 바이어스 및 초기 자세 추정
- 상보 필터 가중치(alpha) 조절
- Roll·Pitch 시간 그래프
- 기준 자세 CSV가 있으면 MAE 및 RMSE 계산
- 추정값 CSV 다운로드

## 주의 사항
- 초기 보정 구간에는 센서가 정지해 있어야 합니다.
- 현재 구현은 PPC-Dataset의 축 방향과 단위를 기준으로 합니다. 다른 기기의 데이터는 축 방향과 부호를 먼저 확인해야 합니다.
- 가속도계와 자이로스코프만으로는 Heading을 안정적으로 보정할 수 없어 Roll과 Pitch만 추정합니다.
- 기준 자세 파일을 업로드하지 않으면 RMSE·MAE를 계산하지 않습니다.
- 파일은 브라우저에서 처리되며 서버로 전송되지 않습니다.

## GitHub Pages 배포
1. GitHub에서 새 저장소(repository)를 만듭니다.
2. `index.html`을 저장소 최상위(root)에 업로드합니다. `README.md`도 함께 올릴 수 있습니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Deploy from a branch**를 선택하고 `main` 브랜치와 `/(root)` 폴더를 지정한 뒤 저장합니다.
5. Pages 화면에 표시되는 사이트 주소로 접속합니다.
