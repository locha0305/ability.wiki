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
### v.0.1a
Entity Updated
### v.0.1.1a
Projectile Updated

New variable `self.dir` was updated for Entity
***
> ## 내장 함수
> ###     set_fps
fps(frame-per-second)의 값을 지정합니다

ability.py를 불러온 뒤에 가장 먼저 실행해야 할 함수이며, 
`set_fps([fps])`

로 사용할 수 있습니다.

pygame에서 메인루프에 
`clock.tick([fps])`

와 동일한 fps로 맞추어야 자연스러운 스킬 쿨타임 처리가 가능해집니다.





