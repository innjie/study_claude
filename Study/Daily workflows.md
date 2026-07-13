## 계획하기
- 첫 두단계를 작업하기 위해서는 `Plan Mode` 를 활용할 수 있다.
- Claude는 파일 수정이 불가하지만 내용을 읽어서 정보를 모을 수는 있다.
- 단축키 : `Shift + Tab`
ex) `I need to add WebP conversion to our image upload pipeline. Figure out where in the pipeline it should happen, whether we need new dependencies, and how to approach it.`
- 입력하면 수행계획 출력, 내용 확인해서 적용

## 코드 적용
- 실행계획이 완료되기 전에 트러블 슈팅 진행
1. 성공 비판 정의
- Claude의 성공함을 확인하기 위해서 수행에 대한 결과 파ㅣㄹ요
2. 도구 추가
- 도구는 목표를 수행하거나 전후작업을 생략할 수 있음
3. 테스트환경 포함
- 테스트 환경을 포함하여 잘못된 결과 방지

## 커밋
- 결과가 완성되었다면 code review를 호출한다.


# 컨텍스트 관리

## 컨텍스트 윈도우란?
- Claude가 가질 수 있는 방대한 메모리 공간
- 프롬프트를 입력할때마다 Claude는 파일을 읽고 도구를 실행하고, 결과를 도출한 후 컨텍스트 윈도우에 추가한다.
- 제한된 공간이 있기 때문에 어떻게 효율적으로 쓸지 생각이 필요하다.
- 제한을 다 채우게 되면, 자동적으로 컴팩작업을 수행한다.

## 커맨드
- `/compact` 으로 컴팩 수행
- `/context` 이전 대화내용 초기화
- `/context` 컨텍스트 상태 확인
- MCP 서버와 서브 에이전트 활용이 중요하다.

## 코드 리뷰

### 서브에이전트로 리뷰하기
- PR을 하기전에 서브에이전트에 변경사항을 리뷰하는것이 가능하다.
- 코드리뷰 서브에이전트를 생성할때, readonly로 생성해야 한다. 이슈를 설정할 수는 있지만 파일을 수정하는것은 안된다.
- `/commit-push-pr` 은 commit, push, PR 생성을 한번에 관리한다.
- 슬랙 MCP 서버가 있다면 자동적으로 PR 링크를 생성할 수 있다.


