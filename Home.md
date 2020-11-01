# abilty

***


> ## 차례
1. 개요
2. 업데이트 로그

3. 내장 함수
    - set_fps

4. 내장 클래스
    - Entity
    - Projectile
    - Skill
    - t_Entity
5. 새로운 스킬 만들기

***
> ## 개요
### abilty
ability는 python 3.x와 pygame 1.9.x를 위한 능력자 라이브러리로 :
- 엔티티
- 발사체
- 스킬

을 지원합니다

***
> ## 업데이트 로그
### v0.1a
Entity Updated
### v0.1.1a
Projectile Updated
### v0.1b
Projectile Modified

Entity `use_skill` method updated

Skill Updated

### v0.1-release candidate 1
Entity and Projectile modified, should add ALL ENTITY or ALL PROJECTILE tag when __init__

Mainloop(ALL_ENTITY, ALL_PROJECTILE) function added

- additional description for Mainloop(this will be removed in future versions)
    - Destroy Entities that have lower hp than 0
    - Draw Entities and Projectile Automatically
    - Advance Entities and Projectile
    - tick cooltime Automatically for Entities

New variable `self.dir` was updated for Entity
***
> ## 내장 함수
> ###     set_fps
fps(frame-per-second)의 값을 지정합니다

ability.py를 불러온 뒤에 가장 먼저 실행해야 할 함수이며, 
`set_fps(<fps>)`

로 사용할 수 있습니다.

pygame에서 메인루프에 
`clock.tick(<fps>)`

와 동일한 fps로 맞추어야 자연스러운 스킬 쿨타임 처리가 가능해집니다.
***
> ## 내장 클래스
> ###    Entity
ability에서 Entity는 개체로

- 채력
- 마나
- 스킬

을 가지고 있습니다.
> #### Method
- `self.goto(<x>, <y>)`

Entity를 강제로 (x, y)로 보냅니다.
- `self.advance()`

Entity를 (x + dx, y + dy)로 보냅니다.
- `self.attach(<스킬 이름>)`

Entity에게 특정 스킬을 할당합니다.

이때 스킬은 먼저 attach 한 순으로 self.skill에 저장됩니다.
- `self.detach(<스킬 이름>)`

Entity에서 특정 스킬을 제거합니다.
- `self.collide_entity(<엔티티 이름>)`

Entity가 다른 엔티티와 충돌하였는지를 판정하여 `boolean` 형식으로 반환합니다.
- `self.collide_projectile(<발사체 이름>)`

Entity가 다른 발사체와 충돌하였는지를 판정하여 `boolean` 형식으로 반환합니다.
- `self.use_skill(<스킬 이름>)`

특정 스킬을 사용합니다.
- `self.active_cooltime_tick()`

스킬의 액티브 시간(쿨타임)을 위에서 정한 fps만큼 줄입니다.
- `self.draw(<스크린>)`

스크린에 Entity를 그립니다.

> #### Variables
- `self.x`, `self.y`

Entity의 x, y 값
- `self.dx`, `self.dy`

Entity의 x의 변화량과 y의 변화량
- `self.dir`

Entity의 방향

`Right = 1, Left = -1`
- `self.hp`

Entity의 채력
- `self.mp`

Entity의 마나
- `self.image`

Entity의 이미지
- `self.skill`

Entity의 스킬 리스트
- `self.skill_mp`

Entity의 스킬 시전비용(마나) 리스트
- `self.skill_cooltime`

Entity의 스킬 시전까지 남은 시간(쿨타임) 리스트
- `self.skill_max_cooltime`

Entity의 각 스킬의 시전시간
- `self.hitbox`

Entity의 히트박스


> ###    Projectile
ability에서 Projectile은 발사체로

- 특정 발사체 오브젝트에 속해있는 것들의 위치정보

를 가지고 있습니다.
> #### Method
- `self.add(<x>, <y>, <방향>)`

Projectile 오브젝트에 특정 방향, x, y 값을 갖는 발사체를 추가합니다.
- `self.destroy(<발사체 번호>)`

특정 발사체를 삭제합니다.
- `self.goto(<발사체 번호>, <x>, <y>)`

특정 발사체를 강제로 (x, y)로 보냅니다.
- `self.advance()`

모든 발사체를 (x + dx, y + dy)로 보냅니다.
- `self.draw(<스크린>)`

모든 발사체를 스크린에 그립니다.

> #### Variables
- `self.dx`, `self.dy`

Projectile의 x 변화량과 y 변화량
- `self.position`

Projectile에 속해있는 발사체들의 위치 리스트

각 원소는 `[x, y]`형태로 저장됨
- `self.image`

Projectile의 이미지

> ###    t_Entity
ability에서 t_Entity는 태그된 개체로

- 묶여있는 Entity들

을 가지고 있습니다.

***
> ## 새로운 스킬 만들기
스킬에는 다음과 같은 요소가 포함되어야 합니다.

- 변수 : 
`self.mp`, `self.cooltime`
- 함수 : `self.active()`

스킬 클래스는 다음과 같이 작성합니다.

    class <스킬 이름>(ability.Skill):
        def __init__(self):
            self.mp = <스킬 사용 비용(마나)>
            self.cooltime = <스킬 재사용 시간(Ms)>
        def active(self, caster):
            <스킬 발동시 내용, caster는 스킬 시전자>

따라서 나선환을 소환하는 예시 스킬인 a_spiral은

    class a_spiral(ability.Skill):
        def __init__(self):
            self.mp = 10
            self.cooltime = 600
        def active(self, caster):
            spiral.add(caster.x + caster.dir * 5, caster.y, caster.dir)
            spiral.dx = 6


이렇게 작성되어 있습니다.


