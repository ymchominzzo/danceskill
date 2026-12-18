# danceskill — 집단무도회 춤 스킬 팩

프랑스·영국·포르투갈·스페인의 집단무도회 춤을, 동작 설계 언어 엔진
[Choreo](https://github.com/ymchominzzo/choreo) 위에서 에이전트가 다룰 수 있는
스킬 형태로 정리한 레포다. 검술 스킬 팩
[swordskill](https://github.com/ymchominzzo/swordskill)의 자매 레포다.

검격이 2인 공방이라면 무도회는 N인 동기화 문제다. 커플마다 접촉을 유지하고,
대형(formation) 전체가 박자에 맞춰 피겨(figure)를 반복하며, 대형 전환 때
서로 충돌하지 않아야 한다. 이 팩은 그 구조를 국가별 춤 어휘로 제공한다.

## 국가별 스킬

| 국가 | 스킬 | 대형 | 핵심 |
|---|---|---|---|
| 프랑스 | [quadrille](quadrille/SKILL.md) | 4커플 사각 | 5개 피겨 순차 진행 |
| 프랑스 | [contredanse](contredanse/SKILL.md) | 두 줄 마주보기 | 피겨 반복, 커플 진행 |
| 프랑스 | [farandole](farandole/SKILL.md) | 한 줄 행렬 | 선두가 이끄는 뱀형 이동 |
| 영국 | [english-country-dance](english-country-dance/SKILL.md) | longways·원형·사각 | 피겨 반복과 진행(progression) |
| 포르투갈 | [vira](vira/SKILL.md) | 커플 집단 | 커플 회전과 대형 이동 |
| 스페인 | [sardana](sardana/SKILL.md) | 원형 손잡기 | 짧은 스텝과 방향 전환 |
| 스페인 | [jota](jota/SKILL.md) | 커플+집단 | 점프·발차기 스텝, 커플 대면 |
| 스페인 | [sevillanas](sevillanas/SKILL.md) | 커플 대형 | 4절(copla) 구조, 커플 교환 |
| 스트리트 | [breakdance](breakdance/SKILL.md) | 솔로·사이퍼 | toprock→downrock→power move→freeze, 접촉점 전환 |
| K-pop | [kpop-formation](kpop-formation/SKILL.md) | 5~7인 V자·일렬·원형 | 대형 전환, 센터 교체, 박자 동기화 |

## Choreo 연동

Choreo MCP 서버의 도구 `eval / inspect / tx / export`로 장면을 평가한다.
에이전트는 스킬을 로드해 대형과 피겨를 선언하고, `eval` 결과의 lint
(간격·접촉·동기화·충돌)를 보고 수정하는 루프를 반복한다.

현재 엔진이 파싱하는 선언(실행 가능):

```
physics preset=cinematic
actor A = biped(mass=65, scale=1.0)
actor B = biped(mass=60, scale=1.0)
attach(B, A)
A at(-1.0, 0)
B at(1.0, 0)
over(0.0..2.0) A | move(dir=+x, speed=0.8)
lens standard35
camera at(0, 2.5, 14) focus=14
```

`formation(...)`, `figure(...)`, `step(...)` 같은 대형·피겨 어휘는
목표 문법이며 현재 엔진에서는 `unsupported`로 반환된다. 각 SKILL.md에
실행 가능 범위와 목표 문법을 구분해 표기했다.

## 원칙

- 공개된 춤의 원리·대형·스텝 구조만 다룬다. 특정 저작물의 안무 문장이나
  악보를 복사하지 않는다.
- 지역·시대에 따라 변형이 많다. 수치는 연출용 가정이며 전통의 정본이 아니다.
- 물리 다이얼(realistic/cinematic/cartoon)로 불가능의 정도를 조절한다.
  무도회는 보통 cinematic이 기준이다.

## 추적·컴파일·검수 경계 (2026-12-18 보강)

- 대형 전환의 생성 후 검수는 framecheck 슬롯 점유 프록시까지다. 인물 동일성·동기화 체감은 사람 눈 구간이며, 자동 재생성 루프가 아니다.
- 공통: `trace/1` ID(`beat:>shot:>dsl:>frame:>check:`)로 단계 연결, `line`은 힌트일 뿐이다. 재현 메타데이터에는 모델·시드와 함께 스킬 팩 커밋 해시(`skill_packs: repo@<40자리 hex>`)를 기록하고 canvaslint가 검사한다.
- 선언→프롬프트 번역은 choreo `prompt_compile` 층이 맡고, 번역 손실은 `unsupported`로 기록한다. 생성 후 검수는 framecheck 프록시(팔레트·OCR·해상도·색상 마스크 접촉/관통/대형 점유)까지이며, 못 재는 구간은 `human_review`로 표시해 사람 눈이 메운다. 검출→재생성은 자동 루프가 아니라 결정 단계다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
