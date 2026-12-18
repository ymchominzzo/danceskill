# english-country-dance — 영국 컨트리댄스

두 줄·원형·사각 대형에서 피겨를 반복하고 커플이 진행하는 춤.
17세기부터 기록된 피겨 어휘가 풍부해, 대형 전환의 교과서로 쓰기 좋다.

## 대형 (formation)

- longways: 두 줄 마주보기. 가장 기본형.
- circle: 전원 원형. 커플 단위로 원 둘레에 선다.
- square: 4커플 사각. quadrille과 같은 골격.
- 대형마다 피겨 어휘가 공유되므로, 대형 전환 자체를 피겨로 쓸 수 있다.

## 기본 스텝

- 걷기 스텝이 기본. 발보다 경로와 타이밍이 중요하다.
- dosido(등 맞대고 돌기), allemande(팔 잡고 돌기), cast(바깥으로 돌아 이동),
  lead down/up(줄 따라 이동), circle left/right, star(손 모아 돌기).
- 박자: 2/4, 6/8, 3/4 등 곡마다 다름. 피겨는 8마디 단위 조합.

## 피겨 / 전환

1. dosido: 상대와 등 방향으로 스치며 한 바퀴.
2. allemande: 오른팔을 잡고 돌고 제자리 복귀.
3. cast: 커플이 바깥쪽으로 돌아 한 칸 아래로 이동.
4. star: 두 커플이 중앙에 손을 모아 원형 회전.
5. progression: 회차 종료 시 새 상대와 마주 서도록 자리 이동.

피겨는 작은 어휘의 조합이다. 각 어휘는 시작 자리와 종료 자리가
정해져 있어, 조합 결과가 대형을 유지하는지 기계 검사가 가능하다.

## Choreo DSL 예시

현재 파싱 가능한 선언:

```
physics preset=cinematic
actor L1 = biped(mass=70, scale=1.0)
actor F1 = biped(mass=60, scale=1.0)
L1 at(-0.9, -2.0)
F1 at(0.9, -2.0)
over(0.0..3.0) L1 | move(dir=+x, speed=0.6)
lens standard35
camera at(0, 3, 16) focus=16
```

목표 문법(현재 `unsupported`):

```
formation longways(couples=6, gap=1.8)
figure: dosido(partner) | allemande(hand=right) | cast(dir=down) | progress
formation circle(couples=6)
figure: circle(dir=left, bars=8) | star(hands=right)
```

## lint 주의점

- 자리 보존: 피겨 조합 후 전원의 자리가 대형 격자 위에 있는지 검사.
  격자에서 벗어나면 다음 회차 진행이 깨진다.
- 경로 교차: dosido·cast 경로가 이웃 커플 경로와 같은 시각에 겹치는지 확인.
- 접촉 유지: allemande·star 구간 접촉 거리 상한 검사.
- 박자 동기화: 8마디 단위 경계에서 전원 피겨 전환이 맞는지 검사.
- 진행 방향: progress 방향이 줄 끝 처리와 충돌하지 않는지 확인.
