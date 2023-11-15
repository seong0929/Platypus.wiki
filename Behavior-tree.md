# 공통적인 트리
![image](https://github.com/seong0929/Platypus/assets/50050003/685b5b31-28fa-4ae5-af8a-fe32b2072d32)

## 간단 설명
- Tree: 트리 구조, 트리 실행(깊이 우선)
- Node: 노드와 노드 상태 확인, 상위 존재 및 정보 전달, 실행
  - 작업: Task...
  - 조건: Check...
- Sequence: 자식 노드를 순서대로 실행하기 위한 노드
- Selector: 자식 노드 가운데 하나를 실행하기 위한 노드
- Inverter: 노드의 결과를 반대로 출력하는 노드

BT가 Running하는 노드가 있다면 해당 노드를 반복한다.
Sequence, Selector변화
lastRunningNodeIndex를 사용하여 Running Index 세팅

## Task Node의 변화
- Running: 진행중, Success: 완료, Failure: 실패(interrupt됨)
- Skill의 Execute나 return하는 bool값에 따라 Running or Success

### 노드 네이밍
- Check: 행동 노드(Task, Do, Duty)에 들어가기 전 조건 확인 노드
- Do: 언제든 실행되고, 멈추는 노드 (ex: Idle, Move)로 Success만 반환한다.
- Task: 동작이 한번 실행되면 동작이 끝날 때까지 계속 실행되는 노드 (ex: skill, Ult, Attack)로 Running: 진행중, Success: 완료, Failure: 실패(interrupt됨) 반환한다.
   - 오직 Duty에 의해서만 interrupt된다. ex) Summon의 CheckCriricalEvent를 통해 확인
- Duty: Task가 있더라도 무조건 돌입해야하는 노드 (ex:Die, CC)로 Running: 진행중, Success: 완료, Failure: 실패 반환한다.
   - 우선 순위가 높은 다른 Duty에 의해서 interrupted될 수 있다. 그렇기 때문에 Duty는 명시적으로 Failure를 리턴하는 경우를 써야한다. ex: CC 상태에서 죽는 경우
- Get Set Clear Data는 루트 노드에만 저장 및 불러오기가 되도록
  - FindRootNode(): Root반환하는 method