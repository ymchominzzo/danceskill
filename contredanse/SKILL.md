# contredanse — 프랑스 콩트르당스

두 줄이 마주 서서 같은 피겨를 반복하는 춤. 영국 컨트리댄스가 프랑스에
건너가 다듬어진 형태이며, quadrille의 모태 중 하나다.

## 대형 (formation)

- 남녀(또는 리드/팔로우) 두 줄이 마주 본다. 줄 간격 1.5~2m(가정).
- 인접한 두 커플이 한 세트로 피겨를 수행하고, 끝나면 한 칸 진행한다.
- 줄이 길수록 진행(progression)이 길어진다. 끝 커플은 한 회차 쉰다.

## 기본 스텝

- 걷기·옆걸음·작은 점프. 스텝보다 피겨의 정확성이 우선이다.
- 전진·후퇴(advance/retire), 손잡고 돌기, 자리 교환, 아치 통과.
- 박자: 2/4 또는 6/8, 피겨는 16~32마디 반복.

## 피겨 / 전환

1. 마주 본 상대에게 전진했다 후퇴한다.
2. 파트너와 손잡고 한 바퀴 돈다.
3. 옆 커플과 교차해 자리를 바꾼다.
4. 두 커플이 원을 만들어 돈다.
5. 진행: 각 커플이 줄 방향으로 한 칸 이동해 새 상대와 마주 선다.

반복이 핵심이다. 같은 피겨를 상대만 바꿔 반복하므로, 한 회차의
위치 오차가 누적되면 줄 전체가 어긋난다.

## Choreo DSL 예시

현재 파싱 가능한 선언:

```
physics preset=cinematic
actor L1 = biped(mass=70, scale=1.0)
actor F1 = biped(mass=60, scale=1.0)
L1 at(-0.9, -3.0)
F1 at(0.9, -3.0)
over(0.0..2.0) L1 | move(dir=+x, speed=0.5)
lens wide24
camera at(0, 3, 18) focus=18
```

목표 문법(현재 `unsupported`):

```
formation longways(couples=8, gap=1.8)
figure: advance_retire | turn(partner) | circle(couples=2) | progress(dir=down)
repeat until end_of_line
```

## lint 주의점

- 줄 간격: 전진 폭이 줄 간격의 절반을 넘으면 상대와 충돌한다.
- 진행 누적 오차: 회차마다 자리 오차가 쌓이는지 검사. 허용 오차 초과 시 경고.
- 접촉 유지: turn 구간 파트너 거리 상한 검사.
- 박자 동기화: 전 커플의 피겨 시작 시각 편차가 마디의 일정 비율을 넘으면 경고.
- 끝 커플 처리: 줄 끝에서 쉬는 커플이 진행 경로를 막지 않는지 확인.
