# breakdance — 브레이킹

솔로 중심의 스트리트 댄스. 서서 추는 toprock에서 바닥으로 내려가
downrock·power move를 거쳐 freeze로 멈추는 구조가 기본이다.
무도회 대형 춤과 달리 접촉 상대가 없고, 지면 접촉점 전환이 핵심이다.

## 어휘

### toprock
- 서서 하는 스텝·제스처. 진입 구간이며 박자를 잡는다.
- 지면 접촉: 발 1~2점. 무게중심은 발 사이.

### downrock (footwork)
- 손을 짚고 발로 바닥을 쓸며 도는 구간. 6-step이 대표 패턴.
- 지면 접촉: 손 1~2점 + 발 1점, 접촉점이 계속 교체된다.
- 무게중심이 접촉 삼각형 안에 있어야 넘어지지 않는다.

### power move
- 회전 운동량을 이용한 큰 동작. 윈드밀(어깨·등을 축으로 다리 회전),
  헤드스핀(머리 접촉점 회전), 플레어(손 접촉, 다리 원형 회전).
- 지면 접촉: 1~2점. 회전축과 각속도가 동작을 결정한다.
- 실제 각속도는 마찰·근력 한계가 있다. 연출에서는 물리 다이얼로 조절한다.

### freeze
- 정지 포즈. 한 손·팔꿈치·머리 등 적은 접촉점으로 몸을 고정한다.
- 무게중심이 접촉점 수직선 위에 있어야 유지된다. 벗어나면 무너진다.

## 지면 접촉점 전환

동작 연결은 접촉점 집합의 교체로 기술한다.

```
toprock:    {foot.L, foot.R}
downrock:   {hand.L, foot.R} -> {hand.R, foot.L} -> ...
windmill:   {shoulder.L} -> {back} -> {shoulder.R} (연속 롤링)
headspin:   {head} + 가끔 {hand} 보조
freeze:     {hand.R, elbow.R} 또는 {head, hand.L, hand.R}
```

전환 순간에 무게중심이 새 접촉점 집합의 지지 영역 밖에 있으면
넘어짐으로 판정한다. power move는 회전 운동량이 이 판정을 완화한다.

## 물리 다이얼

- realistic: 실제 각속도·체공 한계. 헤드스핀 지속 시간 제한.
- cinematic: 기본값. 회전 지속·전환 속도를 연출용으로 과장.
- cartoon: 접촉점 없이 도는 것도 경고만. 불가능의 정도를 수치로 보고.

## Choreo DSL 예시

현재 파싱 가능한 선언:

```
physics preset=cinematic
actor B1 = biped(mass=65, scale=1.0)
B1 at(0, 0)
over(0.0..2.0) B1 | move(dir=+x, speed=0.5)
lens wide24
camera at(0, 1.5, 8) focus=8
```

목표 문법(현재 `unsupported`):

```
B1 | toprock(bars=2) | drop(to=downrock)
B1 | six_step(dir=cw, bars=2) | windmill(turns=3, exaggerate=1.5)
B1 | headspin(turns=5) | freeze(pose=baby, hold=2.0)
```

## lint 주의점

- 접촉점: 선언된 접촉점 집합으로 무게중심을 지지할 수 없으면 차단.
  freeze는 지지 영역 여유율을 수치로 보고한다.
- 회전: 각속도가 프리셋 한계를 넘으면 경고(realistic은 차단).
  회전축이 접촉점을 벗어나면 축 이탈 경고.
- 지면 침투: 손·머리·어깨 등 접촉 부위 외의 신체 노드가 지면 아래로
  내려가면 침투 오류. 다리 궤적이 바닥을 스치는 것은 허용 오차 내 경고.
- 전환 연속성: 접촉점 교체 시 이전 접촉 해제와 새 접촉 성립 사이에
  무접촉 구간이 길면 낙하로 판정한다(cartoon 제외).
- 간격: 배틀·사이퍼 대형에서는 다른 댄서와의 최소 거리 유지.
