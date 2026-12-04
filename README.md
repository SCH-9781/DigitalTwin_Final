# Task 2 · 물체 상태 기반 릴리스 제어 | 석찬희

| [![블록 밀기](alpha.gif)](alpha.mp4) | [![공 던지기](beta.gif)](beta.mp4) |
|---|---|
| ![블록](task2/results/placeholder/alpha.gif) | ![공](task2/results/placeholder/beta.gif) |
|---|---|
|α: 블록 밀기|β: 한 번 튀겨 바구니에 넣기|


Panda가 물체와 접촉하는 동안 MuJoCo에서 물체의 위치와 속도를 읽는다. 지금 손을 떼면 도달할 위치를 예측하고, 진행 방향으로 예측점이 목표에 도달하는 순간 블록에서 손을 뒤로 빼거나 그리퍼를 연다.

* **블록** — 수평면에서 운동 마찰에 의한 감속을 μg로 두고 현재 위치에 정지거리 v²/(2μg)를 속도 방향으로 더한다. 로봇이 블록에 접촉한 뒤에만 분리 조건을 적용한다.
* **공** — 공의 높이와 수직 속도로 첫 충돌 시간을 구한다. 충돌 후 수직 속도는 반발계수 e, 수평 속도는 유지율 kt로 계산해 바구니 바닥 높이에 도달할 위치를 예측한다. 그리퍼 분리 지연은 수평 등속 18 ms로 근사한다. 손을 여는 조건은 들어 올린 공의 수평 진행 속도가 0.2 m/s를 넘고 수직 속도 크기가 0.05 m/s 미만일 때 검사한다.
* **비교 조건** — 같은 물성, 접근 경로, 시작 자세와 목표(seed 0–9)를 사용한다. scheduled는 계획된 시각에 분리하고 feedback은 진행 방향의 예측점으로 결정한다. 예측점이 목표에 닿지 못하면 정해진 시간에 분리하며 JSON의 trigger에 timeout으로 기록한다.

## 실행

저장소 루트에서 아래 명령을 실행한다.

```bash
pip install -r requirements.txt
cd task2
git clone --depth 1 --filter=blob:none --sparse https://github.com/google-deepmind/mujoco_menagerie.git third_party/mujoco_menagerie
git -C third_party/mujoco_menagerie sparse-checkout set franka_emika_panda
python run.py --task alpha --video
python run.py --task beta --video
```

성과는 [시행별 원자료와 시연 영상](task2/results/placeholder)에 기록했다. placeholder는 가상 물성이다. 블록 μ는 트윈 설정에서 읽고, 공의 e=0.75 및 kt=0.72는 가정값이다. Task 1 보정 후 트윈 JSON에 release_model 항목으로 mu, e, kt를 지정할 수 있다. 새 트윈은 --twin 이름 또는 JSON 경로로 선택한다. 이 방법은 시뮬레이터가 제공하는 상태를 사용하며, 진행 방향에 수직인 오차를 직접 제어하지 않는다.

개인 구현은 [릴리스 제어와 평가](task2/run.py) 및 이에 맞게 수정한 밀기·던지기 동작이다. 환경, IK 제어, 접근·파지 궤적과 성공 판정은 [팀 공통 기반 코드](https://github.com/55155/DigitalTwin_final)를 사용했다.

## 기본 트윈 결과

| 과제 | 분리 방식 | 성공 | 평균 위치 오차 | 시간 제한 분리 |
|---|---|---:|---:|---:|
| alpha | scheduled | 9/10 | 1.37 cm | 0 |
| alpha | feedback | 10/10 | 1.10 cm | 0 |
| beta | scheduled | 10/10 | 5.36 cm | 0 |
| beta | feedback | 10/10 | 3.88 cm | 0 |
